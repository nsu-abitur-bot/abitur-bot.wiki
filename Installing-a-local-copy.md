# Установка локальной копии

Инструкция для разработчика по запуску `abitur-bot` локально без Docker. Веб-панель `abitur-web` устанавливается отдельно по `README.md` в её репозитории.

## 1. Установить `uv`

```sh
# Linux/macOS
brew install uv

# Windows (PowerShell)
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

## 2. Установить зависимости

```sh
uv sync
```

## 3. Настроить переменные окружения

```sh
# Linux/macOS
cp .env.example .env
# Windows
copy .env.example .env
```

Полный список переменных и их назначение — см. [System-deployment](https://github.com/nsu-abitur-bot/abitur-bot/wiki/System-deployment).

Дополнительно для локальной разработки:
- `TEST_DB_NAME` — имя БД для интеграционных тестов (по умолчанию `abitur_test`). Тесты создают и пересоздают эту базу, поэтому она должна отличаться от рабочей `DB_NAME`.

Для работы потребуются запущенные локально (или доступные по сети) PostgreSQL и Redis. Параметры подключения — `DB_HOST/DB_PORT/DB_USER/DB_PASSWORD/DB_NAME` и `REDIS_URL`.

## 4. Запустить компоненты

Каждый сервис запускается в отдельном терминале. Бот при старте сам инициализирует БД и применяет миграции (`db/postgres/init_db.py` вызывается из `main.py`), поэтому отдельно запускать `init_db.py` не нужно.

```sh
# Telegram + MAX боты (инициализирует БД при старте)
uv run python main.py

# FastAPI бэкенд админ-панели (порт 8000)
uv run uvicorn api.main:app --reload --host 0.0.0.0 --port 8000

# Scheduler: парсинг рейтингов и рассылка уведомлений
uv run python -m scheduler.main
```

## 5. Запуск тестов

```sh
uv run pytest -v
```

Тесты используют отдельную БД, указанную в `TEST_DB_NAME`.

## 6. Запуск через Docker

В корне `abitur-bot` лежит `docker-compose.yml`, поднимающий `bot`, `api`, `scheduler`, `postgres` и `redis` одной командой:

```sh
docker compose up -d --build
```

После запуска:
- FastAPI: `http://localhost:8000` (Swagger — `/docs`)
- PostgreSQL: `localhost:5432`
- Redis: `localhost:6379`

Остановка:

```sh
docker compose down
```

Перезапуск с пересборкой:

```sh
docker compose down
docker compose up -d --build
```

Логи конкретного сервиса:

```sh
docker compose logs -f bot
docker compose logs -f api
docker compose logs -f scheduler
```

> Docker-сборка веб-панели `abitur-web` описана в её собственном `docs/docker.md`.
