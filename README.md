# Math Topic Classifier

Я сравнил ruBERT-tiny2 и MathBERT на задаче классификации математических задач по темам. Для каждой модели попробовал два варианта: обучить только классификационную голову и дообучить модель целиком. В конце посмотрел на карты внимания первого слоя.

## Результаты

[Ноутбук с выполненными ячейками](math_topic_classifier.ipynb) содержит повторный запуск на Kaggle. Лучший результат в этом прогоне — **0.4664 validation macro-F1** на седьмой эпохе у полностью дообученного ruBERT-tiny2. Все четыре эксперимента сохранены в [CSV повторного запуска](reports/kaggle_validation_metrics.csv).

### Исходный запуск

Метрики взяты из сохранившихся журналов исходного запуска. Macro-F1 даёт одинаковый вес каждой теме. Accuracy в таблице измерена на последней эпохе.

| Модель | Режим | Пик macro-F1 (эпоха) | Macro-F1 на 7-й эпохе | Accuracy на 7-й эпохе |
|---|---|---:|---:|---:|
| ruBERT-tiny2 | Только голова | 0.4380 (6) | 0.4154 | 0.5806 |
| ruBERT-tiny2 | Полное дообучение | 0.4515 (5) | **0.4498** | 0.6110 |
| MathBERT | Только голова | 0.4464 (5) | 0.4016 | 0.6072 |
| MathBERT | Полное дообучение | **0.4722 (3)** | 0.4204 | 0.5541 |

MathBERT с полным дообучением достиг наибольшего validation macro-F1 на третьей эпохе. К седьмой эпохе его результат снизился с 0.4722 до 0.4204, а ruBERT-tiny2 закончил обучение с 0.4498. Это один запуск на одном разбиении. Метрики на отложенной тестовой выборке в исходных журналах отсутствуют.

![Динамика validation macro-F1 по эпохам](reports/validation-macro-f1.png)

## Запуск

1. Установите зависимости в окружение Python 3.11 или 3.12.

   ```bash
   python -m pip install -r requirements.txt
   ```

2. Скачайте таблицу [из источника Deep Learning School](https://docs.google.com/spreadsheets/d/13YIbphbWc62sfa-bCh8MLQWKizaXbQK9/edit) в формате Excel и сохраните её как `data/data_problems_translated.xlsx`. Ноутбук читает с первого листа столбцы `problem_text` и `topic`. Также можно указать полный путь к файлу через переменную окружения `MATH_DATA_PATH`.
3. Из корня репозитория запустите `python -m jupyterlab`, откройте [math_topic_classifier.ipynb](math_topic_classifier.ipynb) и выполните ячейки сверху вниз. Для первого запуска требуется интернет для загрузки весов. GPU ускоряет полное дообучение MathBERT.

Ноутбук использует стратифицированное разбиение 70/10/20, вход до 128 токенов, линейный классификатор поверх представления `[CLS]` и Adam. После обучения остаются веса последней эпохи. Тестовые примеры используются для просмотра карт внимания.

## Структура

- [math_topic_classifier.ipynb](math_topic_classifier.ipynb) — подготовка данных, обучение, оценка и визуализация внимания.
- [reports/validation_metrics.csv](reports/validation_metrics.csv) — метрики из исходного запуска по эпохам.
- [reports/validation-macro-f1.png](reports/validation-macro-f1.png) — график validation macro-F1.

## Источники

Проект вырос из практической работы по механизму внимания в [Deep Learning School ФПМИ МФТИ](https://dls.samcs.ru/). Предобученные модели и их описание доступны на Hugging Face. [ruBERT-tiny2](https://huggingface.co/cointegrated/rubert-tiny2) · [MathBERT](https://huggingface.co/tbs17/MathBERT)
