# abitur

## Описание проекта

Проект — это мультиплатформенный чат-бот (Telegram и MAX) для абитуриентов НГУ. Он отвечает на вопросы по поступлению и обучению через трёхуровневый конвейер (семантический FAQ-матчер → граф знаний LightRAG → LLM) и помогает абитуриентам отслеживать своё место в рейтинговых списках по СНИЛС, снижая уровень тревожности в период приёмной кампании. Дополнительно проект включает веб-панель администратора для управления базой знаний, FAQ, аббревиатурами и просмотра аналитики.

### Основные функции

1. Ответы на вопросы абитуриентов по поступлению и обучению в НГУ через трёхуровневый конвейер: FAQ-матчер → LightRAG (граф знаний) + ChromaDB (вектор) → LLM (OpenAI / Gemini).
2. Отслеживание места абитуриента в рейтинговых списках по СНИЛС и уведомления о его изменении (Telegram и MAX).
3. Веб-панель администратора: управление базой знаний (документы, URL, FAQ, аббревиатуры, темы), просмотр логов сообщений и аналитики, запуск тестов релевантности.
4. Управление доступом: роли Viewer / Administrator / Superadministrator, авторизация по JWT, регистрация по одноразовым инвайт-кодам.

### Задачи и Цели

Процесс поступления в университет является сложным и в некоторых случаях стрессовым. Бот решает эту проблему, упрощая доступ к информации и автоматизируя процесс мониторинга рейтинговых списков. Кроме того, цель проекта — повысить привлекательность и удобство поступления в НГУ.

### Ожидаемые результаты

Создание инструмента, который снизит уровень тревожности у абитуриентов, предоставит доступ к полной и структурированной информации, а также укрепит имидж НГУ как современного учебного заведения.

## Компоненты системы

- **abitur-bot** — Python 3.12-сервис: Telegram- и MAX-боты (aiogram, maxapi), FastAPI-бекенд админ-панели, scheduler рейтингов, RAG-конвейер (ChromaDB + LightRAG), PostgreSQL (SQLAlchemy + alembic), Redis.
- **abitur-web** — Nuxt 4 веб-панель администратора (Pinia, @nuxt/ui, Tailwind CSS).

## Артефакты

- [План эталонного набора](https://github.com/nsu-abitur-bot/abitur-bot/wiki/Эталонный-набор)

- [Установка локальной копии разработчика](https://github.com/nsu-abitur-bot/abitur-bot/wiki/Installing-a-local-copy)
- [Развертывание системы](https://github.com/nsu-abitur-bot/abitur-bot/wiki/System-deployment)
- [Лимиты LLM](https://github.com/nsu-abitur-bot/abitur-bot/wiki/Лимиты-LLM)
- [SRS](https://github.com/nsu-abitur-bot/abitur-bot/wiki/Software-Requirements-Specification)
- [Project Schedule](https://github.com/nsu-abitur-bot/abitur-bot/wiki/Project-Schedule)
- [План релиза](https://github.com/nsu-abitur-bot/abitur-bot/wiki/План-релиза)
- [Таблица рисков](https://github.com/nsu-abitur-bot/abitur-bot/wiki/Risk-table)
- [Диаграмма Ганта](https://github.com/nsu-abitur-bot/abitur-bot/wiki/Gantt-chart)
- [SAD](https://github.com/nsu-abitur-bot/abitur-bot/wiki/SAD)
