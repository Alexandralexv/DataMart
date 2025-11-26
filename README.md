# DataMart

## 0. Импорты необходимых библиотек

Для выполнения лабораторной работы используются следующие Python-библиотеки:

| Библиотека          | Назначение |
|---------------------|------------|
| `psycopg2`          | Подключение к PostgreSQL на низком уровне. |
| `pandas`            | Работа с табличными данными (DataFrame). |
| `sqlalchemy`        | Создание движка подключения к БД (для `pandas`). |
| `numpy`             | Численные операции и обработка данных. |
| `matplotlib.pyplot` | Базовая визуализация графиков. |
| `seaborn`           | Визуализация. |

Исходный код:
```python
import psycopg2
import pandas as pd
from sqlalchemy import create_engine
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

## 1. Подключение к базе данных PostgreSQL

### 1.1 Параметры подключения
Задаются стандартные параметры локального подключения к PostgreSQL:

- **Пользователь**: `postgres`
- **Пароль**: `postgres`
- **Хост**: `127.0.0.1` (localhost)
- **Порт**: `5432` (стандартный для PostgreSQL)
- **База данных**: `lab10`

### 1.2 Создание движка SQLAlchemy
Для удобной работы с `pandas` создаётся движок подключения через SQLAlchemy с использованием драйвера `psycopg2`.

```python
PG_USER = "postgres"
PG_PASS = "postgres"
PG_HOST = "127.0.0.1" 
PG_PORT = "5432"
PG_DB   = "lab10"

engine = create_engine(
    f"postgresql+psycopg2://{PG_USER}:{PG_PASS}@{PG_HOST}:{PG_PORT}/{PG_DB}"
)
```

## 2. Загрузка и анализ данных

### 2.1 Источник данных
Датасет `heart.csv` содержит медицинские показатели **303 пациентов**, включая:
- Возраст, пол
- Тип боли в груди (`cp`)
- Артериальное давление (`trestbps`)
- Холестерин (`chol`)
- Уровень сахара (`fbs`)
- ЭКГ-результаты (`restecg`)
- Максимальная ЧСС (`thalach`)
- Индуцированная стенокардия (`exang`)
- Депрессия сегмента ST (`oldpeak`)
- ... и другие признаки
- Целевая переменная `target` (0/1 — отсутствие/наличие болезни сердца)

### 2.2 Загрузка в pandas
```python
df = pd.read_csv('heart.csv')
```

### 2.3 Основные характеристики
Размер датасета
```python
df.shape
```
<img width="91" height="28" alt="image" src="https://github.com/user-attachments/assets/98ad80fc-ece0-45bd-ae3c-70d677556b64" />

303 пациента, 14 признаков (включая target).

Пример данных (первые 5 строк)
```python
df.head(5)
```
<img width="739" height="191" alt="image" src="https://github.com/user-attachments/assets/1bc51703-a818-4c5e-a14b-d57b35695967" />


Статистика по числовым признакам
```python
df.describe()
```
<img width="1295" height="282" alt="image" src="https://github.com/user-attachments/assets/77a76bf9-19fb-4371-a830-b706f55d8672" />

Проверка пропущенных значений
```python
df.isna().sum()
```
<img width="97" height="509" alt="image" src="https://github.com/user-attachments/assets/a3f9f67c-a961-4be5-a7a1-6e9462bce311" />

## 3. Предобработка данных

### 3.1 Обработка выбросов
Для числовых признаков `age`, `trestbps`, `chol`, `thalach`, `oldpeak` выполнена очистка от выбросов методом межквартильного размаха (IQR):

```python
numeric_cols = ['age', 'trestbps', 'chol', 'thalach', 'oldpeak']
for col in numeric_cols:
    Q1 = df[col].quantile(0.25)
    Q3 = df[col].quantile(0.75)
    IQR = Q3 - Q1
    lower_bound = Q1 - 1.5 * IQR
    upper_bound = Q3 + 1.5 * IQR
    
    print(col, lower_bound, upper_bound)
    outliers = (df[col] < lower_bound) | (df[col] > upper_bound)
    df.loc[outliers, col] = df[col].median()
```
<img width="261" height="86" alt="image" src="https://github.com/user-attachments/assets/9b3cac75-2e1a-4e28-9f44-b4bf43707933" />


### 3.2 Создание возрастных групп
Непрерывный признак `age` преобразован в категориальный `age_group` с помощью биннинга:

```python
df['age_group'] = pd.cut(df['age'], 
                        bins=[20, 35, 45, 55, 65, 100],
                        labels=['20-34', '35-44', '45-54', '55-64', '65+'])
```

### 3.3 Категоризация уровня холестерина
Признак chol (холестерин, мг/дл) разделён на три категории:
| Категория     | Диапазон |
|-------------|----------------|
| `Нормальный`      | < 200          |
| `Пограничный`  | 	200 – 240          |
| `Высокий`      | 	> 240        |

Код:
```python
df['chol_category'] = pd.cut(df['chol'],
                           bins=[0, 200, 240, 1000],
                           labels=['Нормальный', 'Пограничный', 'Высокий'])
```
<img width="934" height="225" alt="image" src="https://github.com/user-attachments/assets/305e4766-1b0b-4ef4-8f35-7e31a2f52e42" />

## 4. Проектирование витрины данных (Star Schema)

Витрина спроектирована по принципу **звёздной схемы**:
- **Таблицы измерений** (`dim_*`) содержат описательные атрибуты.
- **Таблица фактов** (`fact_examination`) хранит измеримые показатели и ссылки на измерения.

### 4.1 Таблица измерений: `dim_patient`
Содержит информацию о пациенте:

| Поле           | Описание                     |
|----------------|------------------------------|
| `patient_id`   | Первичный ключ (PK)          |
| `age`          | Возраст                      |
| `sex`          | Пол («Мужской» / «Женский») |
| `age_group`    | Возрастная группа            |
| `chol_category`| Категория холестерина        |

Код создания:
```python
dim_patient = df[['age', 'sex', 'age_group', 'chol_category']].copy()
dim_patient['patient_id'] = range(1, len(dim_patient) + 1)
dim_patient['sex'] = dim_patient['sex'].map({1: 'Мужской', 0: 'Женский'})
```

<img width="442" height="448" alt="image" src="https://github.com/user-attachments/assets/4f62c100-f63b-435d-a33c-27c62887069e" />


### 4.2 Таблица измерений: dim_diagnostic
Содержит диагностические параметры:

| Поле           | Описание                     |
|----------------|------------------------------|
| `diagnostic_id`   | Первичный ключ (PK)          |
| `cp`          | Тип боли в груди (код)                     |
| `cp_desc`          | Расшифровка типа боли |
| `fbs`    | Сахар натощак (>120 мг/дл)           |
| `restecg`| Результаты ЭКГ      |
| `exang`          | Стенокардия при нагрузке                     |
| `slope`          | Наклон сегмента ST |
| `ca`    | Количество поражённых сосудов            |
| `thal`| Талассемия       |

#### Расшифровка cp:
```python
cp_mapping = {
    0: 'Типичная стенокардия',
    1: 'Атипичная стенокардия',
    2: 'Боль не связана со стенокардией',
    3: 'Бессимптомно'
}
```
Код создания:
```python
dim_diagnostic = df[['cp', 'fbs', 'restecg', 'exang', 'slope', 'ca', 'thal']].copy()
dim_diagnostic['diagnostic_id'] = range(1, len(dim_diagnostic) + 1)
dim_diagnostic['cp_desc'] = dim_diagnostic['cp'].map(cp_mapping)
```

<img width="714" height="444" alt="image" src="https://github.com/user-attachments/assets/3507411d-46a1-4603-b4b2-2667b18d7f31" />

### 4.3 Таблица фактов: fact_examination
Фиксирует результаты обследования:

| Поле           | Описание                     |
|----------------|------------------------------|
| `exam_id`   | Первичный ключ (PK)          |
| `patient_id`          | Внешний ключ -> dim_patient                     |
| `diagnostic_id`          | Внешний ключ -> dim_diagnostic |
| `trestbps`    | Артериальное давление в покое           |
| `chol`| Уровень холестерина      |
| `thalach`          | Максимальная ЧСС                     |
| `oldpeak`          | Депрессия сегмента ST |
| `target`    | Целевая переменная (0/1 — болезнь?)           |

Код создания:

```python
fact_examination = pd.DataFrame({
    'exam_id': range(1, len(df) + 1),
    'patient_id': dim_patient['patient_id'],
    'diagnostic_id': dim_diagnostic['diagnostic_id'],
    'trestbps': df['trestbps'],
    'chol': df['chol'],
    'thalach': df['thalach'],
    'oldpeak': df['oldpeak'],
    'target': df['target']
})
```

<img width="640" height="447" alt="image" src="https://github.com/user-attachments/assets/85d153ab-46d1-4883-ae60-3048c8c1e653" />

## 5. Создание таблиц в PostgreSQL

Перед загрузкой данных выполнено создание структуры витрины в базе данных `lab10` с помощью SQL-скрипта.

### 5.1 Удаление старых таблиц (если существуют)
```sql
DROP TABLE IF EXISTS fact_examination, dim_patient, dim_diagnostic CASCADE;
```
### 5.2 Создание таблиц
Таблица dim_patient
```sql
CREATE TABLE dim_patient (
    patient_id SERIAL PRIMARY KEY,
    age INTEGER,
    sex VARCHAR(20),
    age_group VARCHAR(10),
    chol_category VARCHAR(20)
);
```
Таблица dim_diagnostic
```sql
CREATE TABLE dim_diagnostic (
    diagnostic_id SERIAL PRIMARY KEY,
    cp INTEGER,
    fbs INTEGER,
    restecg INTEGER,
    exang INTEGER,
    slope INTEGER,
    ca INTEGER,
    thal INTEGER,
    cp_desc VARCHAR(50)
);
```
Таблица fact_examination
```sql
CREATE TABLE fact_examination (
    exam_id SERIAL PRIMARY KEY,
    patient_id INTEGER REFERENCES dim_patient(patient_id),
    diagnostic_id INTEGER REFERENCES dim_diagnostic(diagnostic_id),
    trestbps DECIMAL(5,2),
    chol DECIMAL(5,2),
    thalach DECIMAL(5,2),
    oldpeak DECIMAL(5,2),
    target INTEGER
);
```
<img width="737" height="582" alt="image" src="https://github.com/user-attachments/assets/e000b80c-7273-48a4-a357-cd6299f3b715" />

## 7. Загрузка данных в витрину

Данные из обработанных pandas-датафреймов загружены в соответствующие таблицы PostgreSQL с помощью метода `to_sql()`:

```python
dim_patient.to_sql("dim_patient", engine, if_exists="append", index=False)
dim_diagnostic.to_sql("dim_diagnostic", engine, if_exists="append", index=False)
fact_examination.to_sql("fact_examination", engine, if_exists="append", index=False)
```
<img width="32" height="23" alt="image" src="https://github.com/user-attachments/assets/7ebf45c7-3a7a-41de-b396-8e407bbaef30" />

## 8. Визуализация данных

### 8.1 Распределение пациентов по возрасту и полу  
```python
plt.figure(figsize=(10, 6))
age_sex_data = df.groupby(['age_group', 'sex']).size().unstack()
age_sex_data.plot(kind='bar', color=['lightcoral', 'lightblue'])
plt.title('РАСПРЕДЕЛЕНИЕ ПАЦИЕНТОВ ПО ВОЗРАСТУ И ПОЛУ', fontsize=14, fontweight='bold')
plt.xlabel('Возрастная группа')
plt.ylabel('Количество пациентов')
plt.legend(['Женский', 'Мужской'])
plt.grid(axis='y', alpha=0.3)
plt.tight_layout()
plt.savefig('age_sex_distribution.png', dpi=300, bbox_inches='tight')
plt.show()
```
<img width="452" height="299" alt="image" src="https://github.com/user-attachments/assets/223b7336-56c8-43bc-9c48-87555fd9e784" />

---

### 8.2 Наличие заболеваний по полу  
```python
plt.figure(figsize=(10, 6))
disease_by_sex = df.groupby(['sex', 'target']).size().unstack()
disease_by_sex.plot(kind='bar', color=['lightgreen', 'salmon'])
plt.title('НАЛИЧИЕ СЕРДЕЧНЫХ ЗАБОЛЕВАНИЙ ПО ПОЛУ', fontsize=14, fontweight='bold')
plt.xlabel('Пол (0-Женский, 1-Мужской)')
plt.ylabel('Количество пациентов')
plt.legend(['Здоров', 'Болен'])
plt.grid(axis='y', alpha=0.3)
plt.tight_layout()
plt.savefig('disease_by_sex.png', dpi=300, bbox_inches='tight')
plt.show()
```
<img width="444" height="300" alt="image" src="https://github.com/user-attachments/assets/e9f161ef-2dc7-46e8-94bc-6d915ec8a8c9" />

---

### 8.3 Распределение уровня холестерина  
```python
plt.figure(figsize=(10, 6))
plt.hist(df['chol'], bins=20, color='skyblue', alpha=0.7, edgecolor='black')
plt.axvline(200, color='red', linestyle='--', alpha=0.8, label='Норма (200)')
plt.axvline(240, color='orange', linestyle='--', alpha=0.8, label='Высокий (240)')
plt.title('РАСПРЕДЕЛЕНИЕ УРОВНЯ ХОЛЕСТЕРИНА', fontsize=14, fontweight='bold')
plt.xlabel('Уровень холестерина (мг/дл)')
plt.ylabel('Частота')
plt.legend()
plt.grid(alpha=0.3)
plt.tight_layout()
plt.savefig('cholesterol_distribution.png', dpi=300, bbox_inches='tight')
plt.show()
```
<img width="719" height="418" alt="image" src="https://github.com/user-attachments/assets/ef789e5e-c813-4d86-a115-f439a6a4a319" />

---

### 8.4 Корреляционная матрица  
```python
plt.figure(figsize=(12, 8))
correlation_matrix = df.corr()
mask = np.triu(np.ones_like(correlation_matrix, dtype=bool))
sns.heatmap(correlation_matrix, mask=mask, annot=True, cmap='coolwarm', center=0,
            square=True, fmt='.2f', cbar_kws={'shrink': 0.8})
plt.title('КОРРЕЛЯЦИОННАЯ МАТРИЦА МЕДИЦИНСКИХ ПОКАЗАТЕЛЕЙ', fontsize=14, fontweight='bold')
plt.tight_layout()
plt.savefig('correlation_matrix.png', dpi=300, bbox_inches='tight')
plt.show()
```
<img width="645" height="572" alt="image" src="https://github.com/user-attachments/assets/a34430a9-536f-4640-ae2c-c67f2cf7ed9a" />

---

### 8.5 Давление в покое по группам здоровья  
```python
plt.figure(figsize=(10, 6))
box_data = [df[df['target']==0]['trestbps'], df[df['target']==1]['trestbps']]
plt.boxplot(box_data, labels=['Здоров', 'Болен'])
plt.title('ДАВЛЕНИЕ В ПОКОЕ ПО ГРУППАМ ЗДОРОВЬЯ', fontsize=14, fontweight='bold')
plt.ylabel('Давление (мм рт.ст.)')
plt.grid(axis='y', alpha=0.3)
plt.tight_layout()
plt.savefig('blood_pressure_by_health.png', dpi=300, bbox_inches='tight')
plt.show()
```
<img width="737" height="427" alt="image" src="https://github.com/user-attachments/assets/0e78ce46-322e-4061-ba68-6bb9f84f46c0" />

---

### 8.6 Процент заболеваний по возрастным группам  
```python
plt.figure(figsize=(10, 6))
disease_rate = df.groupby('age_group')['target'].mean() * 100
colors = ['lightgreen', 'lightblue', 'gold', 'orange', 'lightcoral']
bars = plt.bar(disease_rate.index.astype(str), disease_rate.values, color=colors, edgecolor='black')

for bar, value in zip(bars, disease_rate.values):
    plt.text(bar.get_x() + bar.get_width()/2, bar.get_height() + 1, 
             f'{value:.1f}%', ha='center', va='bottom', fontweight='bold')

plt.title('ПРОЦЕНТ ЗАБОЛЕВАНИЙ ПО ВОЗРАСТНЫМ ГРУППАМ', fontsize=14, fontweight='bold')
plt.xlabel('Возрастная группа')
plt.ylabel('Процент заболеваний (%)')
plt.grid(axis='y', alpha=0.3)
plt.tight_layout()
plt.savefig('disease_rate_by_age.png', dpi=300, bbox_inches='tight')
plt.show()
```
<img width="720" height="427" alt="image" src="https://github.com/user-attachments/assets/7d5bc3c1-9e8d-46e2-a8bd-66b718ce9040" />

## 9. Аналитические SQL-запросы

### 9.1 Статистика по возрастным группам
- Общее количество пациентов
- Среднее артериальное давление в покое (округлить до 2 знаков)
- Средний уровень холестерина (округлить до 2 знаков)
- Средний максимальный пульс (округлить до 2 знаков)
- Количество случаев заболеваний сердца
- Процент заболеваний в группе (округлить до 2 знаков)
  
<img width="742" height="454" alt="image" src="https://github.com/user-attachments/assets/c0ced5b6-a717-45d2-9c07-5bec2844bacd" />

### 9.2 Распределение заболеваний по полу
- Пол пациента
- Общее количество пациентов каждого пола
- Количество случаев заболеваний сердца
- Процент заболеваемости для каждого пола (округлить до 2 знаков)
  
<img width="669" height="505" alt="image" src="https://github.com/user-attachments/assets/5b0fe7f8-5474-49c9-9cfc-28c6cbf35161" />

### 9.3 Топ-5 возрастных групп по уровню холестерина
- Возрастная группа
- Категория холестерина
- Количество пациентов в этой комбинации
- Средний уровень холестерина (округлить до 2 знаков)
  
<img width="737" height="816" alt="image" src="https://github.com/user-attachments/assets/e19e860d-53ca-479d-bb5f-4c1d8a4d9917" />

## 10. Подготовка данных для DataLens

Для удобства построения дашбордов создана **денормализованная таблица**, объединяющая все атрибуты из витрины:

```python
datalens_data = pd.merge(fact_examination, dim_patient, on='patient_id')
datalens_data = pd.merge(datalens_data, dim_diagnostic, on='diagnostic_id')
datalens_data.to_csv('heart_disease_datalens.csv', index=False, encoding='utf-8')
```
<img width="1415" height="579" alt="image" src="https://github.com/user-attachments/assets/ee967436-2dc4-40cd-b6b5-031960854c30" />

#### Скрин дашборда из DataLens
<img width="610" height="393" alt="image" src="https://github.com/user-attachments/assets/360ac83c-bea7-4208-bf54-7e4d3ab6c5fa" />
