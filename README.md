# cloud-lab-malanyuk

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/andriymalanuk-dotcom/cloud-lab-malanyuk/blob/main/notebooks/lab_analysis.ipynb)

## Опис проєкту

Навчальний проєкт до лабораторної роботи «Gemini Notebook, Google Colab і GitHub». Аналіз синтетичного набору даних про CI/CD-збірки (pandas, matplotlib).

## Структура репозиторію

- `notebooks/` — notebook з аналізом (`lab_analysis.ipynb`)
- `data/` — навчальний набір даних `builds.csv`
- `docs/` — діаграми та документи

## Як запустити

1. Натисніть кнопку **Open in Colab** угорі.
2. Виконайте **Runtime → Run all**.

## Дані

Набір вигаданий (синтетичний), 40 записів, поля: `pipeline`, `branch`, `duration_s`, `result`, `date`. Персональних даних немає.

## Результати

![Діаграма](docs/chart.png)

Частка невдалих збірок — 12.5%. Найбільше збоїв на етапі integration (28.6%), найдовше виконується етап integration (≈642 с).

## Висновки

Збої зосереджені на етапах integration та unit-tests; посилення перевірок перед ними зменшить кількість невдалих збірок у main.

## Автор

Маланюк Андрій, група ПІ-25-02
