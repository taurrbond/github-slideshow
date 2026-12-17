# Matrix Data

Система структурированного хранения, управления и анализа данных.
5 связанных сущностей: клиенты → проекты → задачи / транзакции, клиенты → контакты.

## Установка

Используйте виртуальное окружение. Установка в системный Python может конфликтовать
с пакетами, установленными менеджером пакетов ОС (например, `blinker`, `PyJWT`
в Debian/Ubuntu), и прерваться с ошибкой `Cannot uninstall ... RECORD file not found`.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r matrix/requirements.txt
```

Дальше все команды — из активированного окружения.

## CLI

```bash
cd matrix

# Добавление данных
python cli.py client  add --name "Acme Corp" --email "ceo@acme.com"
python cli.py project add --client-id 1 --name "Website" --budget 50000
python cli.py task    add --project-id 1 --title "Design" --priority high
python cli.py tx      add --project-id 1 --amount 10000 --type income
python cli.py contact add --client-id 1 --name "Bob Smith" --role CTO

# Просмотр
python cli.py summary
python cli.py client list --status active
python cli.py task list --overdue
python cli.py tx list --from 2026-01-01 --to 2026-12-31

# Отчёты
python cli.py report
python cli.py report --year 2026

# Закрыть задачу
python cli.py task done 1
```

База данных создаётся автоматически в `matrix/matrix.db` при первом запуске.

## Экспорт и импорт

```bash
python cli.py export excel --out report.xlsx     # все листы + сводка + аналитика
python cli.py export csv clients --out out.csv
python cli.py imp csv clients data.csv
```

## Веб-дашборд

```bash
python matrix/web/app.py     # → http://localhost:5050
```

Сводные карточки, вкладки по сущностям, формы добавления, фильтры, выгрузка в Excel.
REST API: `/api/{clients,projects,tasks,transactions,contacts}` и
`/api/analytics/{revenue,cashflow,tasks}`.

## Тесты

```bash
pytest matrix/tests/ -v      # 43 теста: CRUD, фильтры, каскады, аналитика, валидация
```

## MCP-сервер

Подключён через `.claude/settings.json`. Инструменты: `matrix_summary`,
`matrix_query` (только SELECT), `matrix_export_csv`, `matrix_export_excel`,
`matrix_export_json`, `matrix_import_csv`.

```bash
python matrix/mcp_server.py   # запуск вручную, для отладки
```

## Структура

| Файл | Назначение |
|------|-----------|
| `schema.sql` | DDL: таблицы, FK-каскады, CHECK-ограничения, индексы |
| `schema.json` | JSON Schema для внешней валидации |
| `matrix.py` | `MatrixDB` — CRUD и аналитика |
| `models.py` | Pydantic-модели, валидация перед записью |
| `cli.py` | Интерфейс командной строки |
| `exporter.py` | CSV / Excel / JSON |
| `mcp_server.py` | MCP-сервер |
| `web/app.py` | Flask REST API + дашборд |
