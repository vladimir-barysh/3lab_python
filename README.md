# Airbnb ML — Laboratory Work 3

Проект для третьей лабораторной работы: подготовка модели логистической регрессии на датасете Airbnb к сохранению и сохранение в формате `.joblib`.

## Состав проекта

```text
airbnb-ml/
├── .devcontainer/
│   └── devcontainer.json
├── notebooks/
│   └── lab3_python.ipynb
├── models/                  # появится после выполнения ноутбука
│   └── v1.0.0/
│       ├── model.joblib
│       └── metadata.json
├── requirements.txt
└── README.md
```

## Запуск в GitHub Codespaces

1. Создайте GitHub-репозиторий с именем `airbnb-ml`.
2. Загрузите в репозиторий все файлы и папку `.devcontainer` из этого проекта.
3. Откройте репозиторий на GitHub.
4. Нажмите **Code → Codespaces → Create codespace on main**.
5. Дождитесь создания среды и установки библиотек.
6. В Codespaces откройте `notebooks/lab3_python.ipynb`.
7. Выберите Python kernel и запустите ячейки сверху вниз через **Run All**.

## Датасет

Ноутбук загружает открытый датасет New York City Airbnb Open Data через `kagglehub`:

`dgomonov/new-york-city-airbnb-open-data`

CSV не нужно вручную добавлять в репозиторий. Для загрузки датасета среде Codespaces необходим доступ к интернету.

## Результат

После выполнения ноутбука создаются:

- `models/v1.0.0/model.joblib` — сохранённый полный Pipeline;
- `models/v1.0.0/metadata.json` — метаданные и метрики;
- `models/v1.1.0/` — экспериментальная версия модели;
- `requirements.txt` — список используемых Python-библиотек;
- `airbnb_model_package.zip` — архив с моделями и зависимостями (создаётся в рабочей папке Codespaces).

Сохраняется полный Pipeline: заполнение пропусков, масштабирование числовых признаков, One-Hot Encoding и логистическая регрессия. Поэтому при загрузке модели можно передавать исходные столбцы Airbnb.

## Важно

Файл `.joblib` создаётся только после выполнения ноутбука. Не загружайте в GitHub секретные ключи, пароли или личные токены.
