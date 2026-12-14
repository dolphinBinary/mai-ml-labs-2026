# Лабораторные по машинному обучению, МАИ, 2026

Цой Дмитрий, группа М8О-102СВ-26.

Задания: [MikameO/mai-ml-labs-2026](https://github.com/MikameO/mai-ml-labs-2026). Во всех лабах `random_state = 42`.

| Лаба | Тема | Данные | Baseline | Порог | Результат на тесте |
|---|---|---|---|---|---|
| [lab1](lab1/lab1.ipynb) | Регрессия: оценка качества вина | Wine Quality (UCI), без дубликатов | линейная регрессия, R² 0,309 | R² ≥ 0,40 | **R² 0,421**, MAE 0,509 (случайный лес) |
| [lab2](lab2/lab2.ipynb) | Классификация: премиальное вино (`quality ≥ 7`) | то же | логистическая регрессия при пороге 0,5, F1 0,369 | F1 ≥ 0,55 | **F1 0,600**, PR-AUC 0,602 (LightGBM, порог 0,10 по out-of-fold) |
| [lab3](lab3/lab3.ipynb) | Кластеризация клиентов оптовика | Wholesale Customers (UCI) | k-средних на исходных данных, k = 2: ARI 0,167 | ARI ≥ 0,3, кластер ≥ 20 клиентов | **ARI 0,346**, k = 3 после логарифма, наименьший кластер 83 |
| [lab4](lab4/lab4.ipynb) | Байесовская сеть | Maternal Health Risk (UCI, датасет № 21 в таблице группы) | «всегда самый частый класс», balanced accuracy 0,333 | выше baseline | **balanced accuracy 0,538**, log-loss 0,874 (сеть по своему графу, BDeu) |

Ответы на вопросы заданий находятся в конце каждого ноутбука.

## Запуск

Python 3.12. В каждой папке свой `requirements.txt`:

```bash
cd lab1
python -m venv .venv
.venv/Scripts/activate        # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook lab1.ipynb
```

Лабы 1–3 при запуске скачивают данные с UCI, поэтому нужен интернет. Данные лабы 4 лежат рядом с ноутбуком: `lab4/maternal_health_risk.csv` — это файл из архива [UCI 863](https://archive.ics.uci.edu/dataset/863/maternal+health+risk) без изменений, лицензия CC BY 4.0.

Ноутбуки сохранены с выводом всех ячеек. Подбор гиперпараметров в лабах 1 и 2 занимает до 15 минут на 20 потоках.
