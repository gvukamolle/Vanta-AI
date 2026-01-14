# Архитектура Open WebUI

## Общая архитектура

Open WebUI построен как классическое full-stack приложение с разделением на frontend и backend, объединённых в единый Docker-образ для простоты развертывания.

```
┌────────────────────────────────────────────────────────────────┐
│                         КЛИЕНТ                                  │
│              (Браузер / PWA / Desktop App)                      │
└─────────────────────────┬──────────────────────────────────────┘
                          │ HTTP/HTTPS + WebSocket
                          ▼
┌────────────────────────────────────────────────────────────────┐
│                      REVERSE PROXY                              │
│                 (Nginx / Traefik / Caddy)                       │
└─────────────────────────┬──────────────────────────────────────┘
                          │
                          ▼
┌────────────────────────────────────────────────────────────────┐
│                     OPEN WEBUI SERVER                           │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    FRONTEND (Svelte)                      │  │
│  │         Статика: HTML/JS/CSS (Vite build)                │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    BACKEND (FastAPI)                      │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐       │  │
│  │  │   Routers   │  │   Models    │  │   Utils     │       │  │
│  │  │  (25 API)   │  │   (18 ORM)  │  │  (Helpers)  │       │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘       │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐       │  │
│  │  │  WebSocket  │  │  Retrieval  │  │   Storage   │       │  │
│  │  │  (Socket.IO)│  │    (RAG)    │  │ (S3/GCS/Az) │       │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘       │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────┬──────────────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   DATABASE   │  │  VECTOR DB   │  │    CACHE     │
│ SQLite/PgSQL │  │ Chroma/Qdrant│  │    Redis     │
└──────────────┘  └──────────────┘  └──────────────┘
          │
          ▼
┌────────────────────────────────────────────────────────────────┐
│                      LLM PROVIDERS                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │  Ollama  │  │  OpenAI  │  │ Anthropic│  │  Google  │       │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘       │
└────────────────────────────────────────────────────────────────┘
```

## Структура репозитория

```
open-webui/
├── backend/                    # Python backend
│   ├── open_webui/            # Основной пакет
│   │   ├── routers/           # API endpoints (25 модулей)
│   │   ├── models/            # ORM модели (18 сущностей)
│   │   ├── migrations/        # Alembic миграции
│   │   ├── retrieval/         # RAG логика
│   │   ├── socket/            # WebSocket handlers
│   │   ├── storage/           # Cloud storage providers
│   │   ├── utils/             # Утилиты
│   │   ├── tools/             # Встроенные tools
│   │   ├── internal/          # Внутренние модули
│   │   ├── test/              # Backend тесты
│   │   ├── main.py            # FastAPI приложение
│   │   ├── config.py          # Конфигурация
│   │   ├── constants.py       # Константы
│   │   ├── env.py             # Env переменные
│   │   ├── functions.py       # Python functions
│   │   └── tasks.py           # Background tasks
│   ├── data/                  # Данные (volumes)
│   ├── requirements.txt       # Python зависимости
│   ├── dev.sh                 # Dev скрипт
│   ├── start.sh               # Production скрипт
│   └── start_windows.bat      # Windows скрипт
│
├── src/                       # Frontend source
│   ├── lib/                   # Библиотеки
│   │   ├── components/        # UI компоненты
│   │   ├── apis/              # API клиенты
│   │   ├── stores/            # Svelte stores
│   │   ├── utils/             # Утилиты
│   │   ├── types/             # TypeScript типы
│   │   ├── i18n/              # Локализация
│   │   ├── workers/           # Web Workers
│   │   └── pyodide/           # Python в браузере
│   ├── routes/                # SvelteKit routes
│   ├── app.html               # HTML шаблон
│   ├── app.css                # Глобальные стили
│   └── tailwind.css           # Tailwind config
│
├── static/                    # Статические файлы
├── cypress/                   # E2E тесты
├── scripts/                   # Скрипты сборки
├── docker-compose.yaml        # Docker конфиг
├── Dockerfile                 # Docker образ
├── package.json               # NPM конфиг
├── pyproject.toml             # Python проект
├── vite.config.ts             # Vite конфиг
└── svelte.config.js           # Svelte конфиг
```

## Компоненты системы

### 1. Frontend Layer

**Технологии:**
- **Svelte/SvelteKit** — реактивный UI framework
- **TypeScript** — типизация
- **Tailwind CSS** — стилизация
- **Vite** — сборка и HMR

**Ключевые библиотеки:**
- `bits-ui` — UI компоненты
- `@xyflow/svelte` — визуализация графов
- `codemirror`, `@tiptap/*` — редакторы кода и текста
- `i18next` — интернационализация (50+ языков)
- `socket.io-client` — real-time коммуникация
- `mermaid`, `chart.js`, `vega` — визуализация данных

### 2. Backend Layer

**Технологии:**
- **FastAPI** — высокопроизводительный API framework
- **Uvicorn** — ASGI сервер
- **SQLAlchemy** — ORM
- **Alembic** — миграции БД

**Ключевые модули:**
- `python-socketio` — WebSocket server
- `authlib` — OAuth/OIDC
- `langchain` — LLM orchestration
- `transformers` — ML модели
- `chromadb` — векторная БД (default)

### 3. Data Layer

**Основная БД:**
- SQLite (по умолчанию, для простых deployment)
- PostgreSQL (для production)

**Векторные хранилища:**
| БД | Назначение |
|----|-----------|
| ChromaDB | Default, embedded |
| PGVector | PostgreSQL extension |
| Qdrant | Cloud-native vector DB |
| Milvus | Distributed vector DB |
| Elasticsearch | Full-text + vector |
| OpenSearch | AWS-compatible |
| Pinecone | Managed cloud |
| Weaviate | Graph + vector |
| Oracle 23ai | Enterprise |

**Кэширование:**
- Redis — sessions, cache, pub/sub

### 4. Integration Layer

**LLM Providers:**
```
┌─────────────────────────────────────────────────────────────┐
│                    LLM Integration                           │
│                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │  Ollama  │  │  OpenAI  │  │Anthropic │  │  Google  │    │
│  │   API    │  │   API    │  │   API    │  │  Gemini  │    │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘    │
│       │             │             │             │           │
│       └─────────────┴──────┬──────┴─────────────┘           │
│                            │                                 │
│                   ┌────────▼────────┐                       │
│                   │  Unified API    │                       │
│                   │    Gateway      │                       │
│                   └────────┬────────┘                       │
│                            │                                 │
│                   ┌────────▼────────┐                       │
│                   │   Open WebUI    │                       │
│                   │    Backend      │                       │
│                   └─────────────────┘                       │
└─────────────────────────────────────────────────────────────┘
```

## Потоки данных

### Chat Flow
```
User Input → Frontend → WebSocket → Backend → LLM Provider
                                       ↓
                              [RAG if enabled]
                                       ↓
                              Vector DB Query
                                       ↓
                              Context Injection
                                       ↓
                              LLM Generation
                                       ↓
User Display ← Frontend ← WebSocket ← Streaming Response
```

### RAG Flow
```
Document Upload → Text Extraction → Chunking → Embedding
                                                   ↓
                                            Vector Storage
                                                   ↓
Query → Embedding → Similarity Search → Top-K Results
                                                   ↓
                                        Context Assembly
                                                   ↓
                                        LLM + Context → Response
```

## Масштабирование

### Horizontal Scaling
```
                    ┌─────────────────┐
                    │  Load Balancer  │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        ▼                    ▼                    ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│  Open WebUI   │   │  Open WebUI   │   │  Open WebUI   │
│   Worker 1    │   │   Worker 2    │   │   Worker N    │
└───────┬───────┘   └───────┬───────┘   └───────┬───────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            │
                    ┌───────▼───────┐
                    │     Redis     │
                    │  (Sessions)   │
                    └───────┬───────┘
                            │
                    ┌───────▼───────┐
                    │  PostgreSQL   │
                    │  + PGVector   │
                    └───────────────┘
```

### Ключевые настройки для масштабирования
- `UVICORN_WORKERS` — количество worker процессов
- `REDIS_URL` — для shared sessions
- `DATABASE_URL` — PostgreSQL для shared state
- `VECTOR_DB` — external vector DB (Qdrant, Milvus)

## Observability

**Мониторинг:**
- OpenTelemetry интеграция
- Audit logs с настраиваемым уровнем детализации
- Health check endpoints

**Логирование:**
- Loguru для structured logging
- Настраиваемые уровни: `DEBUG`, `INFO`, `WARNING`, `ERROR`
- Audit logs: `NONE`, `METADATA`, `REQUEST`, `REQUEST_RESPONSE`

## Безопасность архитектуры

1. **Network isolation** — internal services за reverse proxy
2. **Secret management** — env vars, не hardcoded
3. **RBAC** — role-based access на уровне API
4. **Rate limiting** — защита от abuse
5. **Input validation** — Pydantic models
6. **CORS** — настраиваемые политики
7. **SSL/TLS** — через reverse proxy
