# Развертывание системы

Следуйте инструкциям ниже, чтобы развернуть систему.

1. Скопируйте файл `.env.example` в `.env`:

```shell
cp .env.example .env
```

2. Откройте файл `.env` и заполните переменные окружения.

Полный список соответствует `.env.example`. Минимально-необходимые для запуска:

### Auth (JWT)
- `SECRET_KEY` — длинная случайная строка. Сгенерировать: `python -c "import secrets; print(secrets.token_hex(32))"`.

### Telegram
- `BOT_TOKEN` — токен Telegram-бота, выдаётся [@BotFather](https://t.me/BotFather).
- `TELEGRAM_SOCKS5_PROXY` — (опционально) SOCKS5-прокси, формат `socks5://user:pass@host:1080`.
- `TELEGRAM_POLLING_LOCK_FILE` — путь lock-файла, чтобы запускался только один polling-процесс (по умолчанию `/tmp/abitur_telegram_polling.lock`).

### MAX
- `MAX_BOT_TOKEN` — токен MAX-бота.

### PostgreSQL
- `DB_HOST` (по умолчанию `localhost`)
- `DB_PORT` (по умолчанию `5432`)
- `DB_USER` (по умолчанию `postgres`)
- `DB_PASSWORD`
- `DB_NAME` (по умолчанию `abitur`)
- `DB_ECHO`, `DB_POOL_SIZE`, `DB_MAX_OVERFLOW` — параметры пула SQLAlchemy.

### Redis
- `REDIS_URL` — например, `redis://localhost:6379`.

### OpenAI
- `OPENAI_API_KEY` — https://platform.openai.com/api-keys
- `OPENAI_SOCKS5_PROXY` — (опционально) прокси для OpenAI API.
- `OPENAI_MODEL` — модель для ответов (по умолчанию `gpt-4o-mini`).
- `OPENAI_MAX_TOKENS`, `OPENAI_TEMPERATURE`, `OPENAI_TIMEOUT_SECONDS` — параметры генерации.
- `OPENAI_GRAPH_MODEL`, `OPENAI_GRAPH_EMBEDDING_MODEL` — модели для LightRAG.
- `OPENAI_MODEL_VISION` — Vision-модель для парсинга PDF.

### Gemini
- `GEMINI_API_KEY`
- `GEMINI_MODEL`, `GEMINI_EMBEDDING_MODEL`, `GEMINI_TEMPERATURE`
- `GEMINI_GRAPH_MODEL`, `GEMINI_GRAPH_EMBEDDING_MODEL`
- `GEMINI_MODEL_VISION`

### Выбор провайдеров
- `LLM_PROVIDER` — провайдер для ответов бота: `openai` или `gemini`.
- `LIGHTRAG_LLM_PROVIDER` — провайдер для LightRAG (LLM + эмбеддинги).
- `PDF_PARSER_PROVIDER` — провайдер для парсинга PDF (`gemini` / `openai`).

### Testing
- `TEST_DB_NAME` — имя БД для интеграционных тестов (по умолчанию `abitur_test`).

### Logging
- `LOG_LEVEL` — `DEBUG | INFO | WARNING | ERROR | CRITICAL` (по умолчанию `INFO`).
- `LOG_DIR` — директория логов (по умолчанию `logs`).

3. Запустите контейнеры:

```shell
docker compose up -d --build
```

Compose поднимет сервисы:
- `bot` — Telegram + MAX боты
- `api` — FastAPI бэкенд админ-панели (порт `8000`)
- `scheduler` — периодический парсер рейтингов и рассылка уведомлений
- `postgres` (порт `5432`) и `redis` (порт `6379`)

4. Если необходимо остановить контейнеры:

```shell
docker compose down
```

5. Перезапуск:

```shell
docker compose down
docker compose up -d --build
```

> Веб-панель администратора (`abitur-web`) разворачивается отдельно — см. её собственный `docs/docker.md`.
