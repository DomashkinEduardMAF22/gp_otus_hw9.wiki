 Шаги:
 1. Убедимся, что MADlib установлен в Greenplum.
 2. Подготовим данные. Допустим, у нас есть таблица `training_data` с признаками и целевой переменной.
 3. Разделим данные на обучающую и тестовую выборки .
 4. Обучим модель на обучающей выборке.
 5. Оценим модель на тестовой выборке.
 Пример данных:
   Предположим, у нас есть таблица `patients` с медицинскими показателями пациентов и целевой переменной `has_disease` (0 или 1).

1)  SELECT madlib.version()

```
-- 1. Генерация реалистичных данных с помощью generate_series
DROP TABLE IF EXISTS patients;
CREATE TABLE patients AS
SELECT 
    id,
    age,
    bmi,
    glucose,
    CASE 
        WHEN (0.05*age + 0.1*bmi + 0.01*glucose - 5 + random()*2) > 0 
        THEN 1 
        ELSE 0 
    END AS diabetes
FROM (
    SELECT 
        generate_series(1,10000) AS id,
        (random()*30 + 30)::FLOAT AS age,        -- возраст 30-60 лет
        (random()*15 + 20)::FLOAT AS bmi,         -- ИМТ 20-35
        (random()*100 + 70)::FLOAT AS glucose     -- глюкоза 70-170 мг/дл
) AS synthetic_data;

-- 2. Разделение данных (80% обучение, 20% тест)
DROP TABLE IF EXISTS train_data;
CREATE TABLE train_data AS
SELECT * FROM patients 
WHERE id <= 8000;

DROP TABLE IF EXISTS test_data;
CREATE TABLE test_data AS
SELECT * FROM patients 
WHERE id > 8000;

-- 3. Обучение модели с подобранными параметрами
DROP TABLE IF EXISTS diabetes_model;
SELECT madlib.logregr_train(
    'train_data',              -- обучающая таблица
    'diabetes_model',          -- таблица для сохранения модели
    'diabetes',                -- целевая переменная
    'ARRAY[1, age, bmi, glucose]', -- признаки
    100,                       -- количество итераций (увеличено)
    'irls',                    -- метод оптимизации
    NULL,                      -- группа (для распределенного обучения)
    'lambda=0.1'               -- регуляризация L2
);

-- 4. Просмотр коэффициентов модели
SELECT unnest(array['intercept','age','bmi','glucose']) AS feature,
       unnest(coef) AS coefficient
FROM diabetes_model;

-- 5. Прогнозирование вероятностей
DROP TABLE IF EXISTS predictions;
CREATE TABLE predictions AS
SELECT 
    t.*, 
    madlib.logregr_predict(m.coef, ARRAY[1, t.age, t.bmi, t.glucose]) AS pred_prob,
    CASE 
        WHEN madlib.logregr_predict(m.coef, ARRAY[1, t.age, t.bmi, t.glucose]) > 0.5 
        THEN 1 
        ELSE 0 
    END AS pred_class
FROM test_data t, diabetes_model m;

-- 6. Расширенная оценка модели
WITH confusion_matrix AS (
    SELECT
        SUM(CASE WHEN diabetes = 1 AND pred_class = 1 THEN 1 ELSE 0 END) AS tp,
        SUM(CASE WHEN diabetes = 1 AND pred_class = 0 THEN 1 ELSE 0 END) AS fn,
        SUM(CASE WHEN diabetes = 0 AND pred_class = 1 THEN 1 ELSE 0 END) AS fp,
        SUM(CASE WHEN diabetes = 0 AND pred_class = 0 THEN 1 ELSE 0 END) AS tn
    FROM predictions
),
metrics AS (
    SELECT
        (tp + tn)::FLOAT / (tp + tn + fp + fn) AS accuracy,
        tp::FLOAT / (tp + fp) AS precision,
        tp::FLOAT / (tp + fn) AS recall,
        2 * (tp::FLOAT / (tp + fp)) * (tp::FLOAT / (tp + fn)) / 
        ((tp::FLOAT / (tp + fp)) + (tp::FLOAT / (tp + fn))) AS f1_score
    FROM confusion_matrix
)
SELECT * FROM metrics;

-- 7. ROC-AUC расчет
DROP TABLE IF EXISTS roc_input;
CREATE TABLE roc_input AS
SELECT 
    diabetes AS true_label,
    pred_prob AS prob
FROM predictions;

SELECT madlib.area_under_roc('roc_input', 'true_label', 'prob') AS auc_roc;

-- 8. Оптимизация порога классификации (пример)
SELECT 
    threshold,
    madlib.roc_point('roc_input', 'true_label', 'prob', threshold) AS point
FROM generate_series(0.1, 0.9, 0.1) threshold;


-- Оценка модели(accuracy)
SELECT 
    SUM(CASE WHEN diabetes = prediction::INT THEN 1 ELSE 0 END)::FLOAT / COUNT(*) AS accuracy
FROM predictions;


 accuracy 
----------
     0.75
```