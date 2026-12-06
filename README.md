# Подготовка данных для классификации товаров

Решение и сохраненные результаты находятся в [notebook.ipynb](notebook.ipynb). Ноутбук читает локальные данные из `dataset`. Команды выполняйте из корня проекта с Python 3.12.

## Запуск с uv

```bash
uv sync --locked
uv run jupyter lab notebook.ipynb
```

## Запуск с pip

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyterlab notebook.ipynb
```

Для повторного выполнения всех ячеек и сохранения результатов из командной строки.

```bash
uv run python -m nbconvert --to notebook --execute --inplace notebook.ipynb
```

При запуске в активированном окружении pip используйте ту же команду, начиная с `python`.
