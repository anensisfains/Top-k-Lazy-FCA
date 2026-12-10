# Top-k Lazy FCA на данных Heart и Churn

Лабораторная работа по Ordered Sets for Data Analysis. Эксперимент проверяет, как число локальных интервальных правил и способ их ранжирования влияют на распознавание пациентов с заболеванием сердца. Ноутбук воспроизводит Basic solution и все семь пунктов Good solution. [Условие и протокол](https://github.com/Al-Toretto/lazy_fca_topk_ranking#experimental-protocol)

## Материалы работы

- Ноутбуки с кодом и результатами: [heart](notebooks/heart_lazy_fca.ipynb) и [churn](notebooks/lazy_fca_churn.ipynb)
- Исходные данные: [Heart](data/raw/heart.csv) и [churn](data/raw/churn.csv)
- [Отчёт в PDF](reports/report.pdf)
- [Редактируемая презентация PowerPoint на английском](reports/presentation.pptx) и [версия для просмотра в PDF](reports/presentation.pdf)
- [Иллюстрация решётки интервальных паттерн-концептов для Heart](reports/heart_concept_lattice.png)
- [Версии зависимостей](requirements.txt)

## Воспроизведение

Эксперимент проверен на Python 3.11.5 в macOS. Выполните команды из корня проекта. Данные уже включены в проект. Для установки пакетов требуется доступ к PyPI.

```bash
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m jupyterlab notebooks/
```

В JupyterLab выберите ядро Python из этого окружения и выполните все ячейки сверху вниз в каждом из двух ноутбуков. В существующем окружении достаточно последней команды. Для полного запуска обоих ноутбуков из терминала с сохранением результатов используйте:

```bash
.venv/bin/python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=120 notebooks/*.ipynb
```

## Данные и метод

### Heart

После исключения одного полного повтора остаются 302 записи, включая 138 с заболеванием. В этой версии Kaggle метка заболевания равна `target = 0`; для оценки используется `disease = 1 - target`. Все пять выбранных измерений заполнены. Первое стратифицированное разбиение 80/20 использует `random_state = 42`. Обучение — 241 пациент, тест — 61. [Датасет Kaggle](https://www.kaggle.com/datasets/nareshbhat/health-care-data-set-on-heart-attack-possibility) · [Определение диагноза UCI](https://archive.ics.uci.edu/dataset/45/heart+disease)

Для запроса каждый обучающий пациент задаёт пять интервалов между соответствующими измерениями и один голос своего класса. Покрытие подсчитывается на обучении с включением границ. Precision кандидата — доля сторонников среди покрытых, support — доля покрытых среди всех обучающих пациентов класса источника. Оба порядка ранжирования используют общий пул и одинаковые бюджеты. При равенстве основной метрики используется вторая метрика, затем индекс источника. При ничьей голосов решает первое правило.


### Churn

После исключения дубликатов остается 2794 наблюдения. Обучение — 2095 клиентов, тест — 699. [Датасет Kaggle](https://www.kaggle.com/datasets/alinoranianesfahani/iranian-churn-dataset)

