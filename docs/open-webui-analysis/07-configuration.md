# Конфигурация и переменные окружения

## Обзор

Open WebUI конфигурируется через переменные окружения. Многие параметры также можно изменить через Admin Panel и они сохраняются в БД (PersistentConfig).

## Общие настройки

### Основные

| Переменная | Описание | Default |
|-----------|----------|---------|
| `WEBUI_URL` | Публичный URL приложения | `http://localhost:3000` |
| `WEBUI_NAME` | Название в UI | `Open WebUI` |
| `PORT` | Порт сервера | `8080` |
| `ENV` | Окружение: `dev` или `prod` | `prod` (Docker) |

### Директории

| Переменная | Описание | Default |
|-----------|----------|---------|
| `DATA_DIR` | Директория данных | `./data` |
| `UPLOAD_DIR` | Директория загрузок | `{DATA_DIR}/uploads` |
| `CACHE_DIR` | Директория кэша | `{DATA_DIR}/cache` |
| `FRONTEND_BUILD_DIR` | Собранный frontend | `../build` |
| `STATIC_DIR` | Статические файлы | `./static` |

### Логирование

| Переменная | Описание | Default |
|-----------|----------|---------|
| `GLOBAL_LOG_LEVEL` | Уровень логов | `INFO` |
| `ENABLE_AUDIT_LOGS_FILE` | Писать audit logs в файл | `True` |
| `AUDIT_LOG_LEVEL` | Детализация audit | `METADATA` |
| `AUDIT_LOGS_FILE_PATH` | Путь к audit файлу | `{DATA_DIR}/audit.log` |

**Уровни AUDIT_LOG_LEVEL:**
- `NONE` — не логировать
- `METADATA` — только метаданные
- `REQUEST` — включая запросы
- `REQUEST_RESPONSE` — полные данные

## База данных

### Основная БД

| Переменная | Описание | Default |
|-----------|----------|---------|
| `DATABASE_URL` | Connection string | `sqlite:///{DATA_DIR}/webui.db` |

**PostgreSQL:**
```bash
DATABASE_URL=postgresql://user:password@localhost:5432/openwebui
```

### Redis

| Переменная | Описание | Default |
|-----------|----------|---------|
| `REDIS_URL` | Redis connection | - |
| `REDIS_KEY_PREFIX` | Prefix для ключей | `open-webui` |

```bash
REDIS_URL=redis://localhost:6379/0
```

### Векторная БД

| Переменная | Описание | Default |
|-----------|----------|---------|
| `VECTOR_DB` | Тип БД | `chroma` |

**ChromaDB:**
```bash
CHROMA_HTTP_HOST=chroma-server
CHROMA_HTTP_PORT=8000
CHROMA_CLIENT_AUTH_PROVIDER=token
CHROMA_CLIENT_AUTH_CREDENTIALS=secret
```

**PGVector:**
```bash
VECTOR_DB=pgvector
PGVECTOR_DB_URL=postgresql://user:pass@localhost:5432/vectors
PGVECTOR_INDEX_METHOD=hnsw
```

**Qdrant:**
```bash
VECTOR_DB=qdrant
QDRANT_URI=http://qdrant:6333
QDRANT_API_KEY=your-key
```

**Milvus:**
```bash
VECTOR_DB=milvus
MILVUS_URI=http://milvus:19530
MILVUS_INDEX_TYPE=HNSW
MILVUS_METRIC_TYPE=COSINE
```

## Аутентификация

### Общие

| Переменная | Описание | Default |
|-----------|----------|---------|
| `WEBUI_AUTH` | Требовать аутентификацию | `True` |
| `ENABLE_SIGNUP` | Разрешить регистрацию | `True` |
| `ENABLE_PASSWORD_AUTH` | Разрешить логин по паролю | `True` |
| `DEFAULT_USER_ROLE` | Роль новых пользователей | `pending` |
| `WEBUI_SECRET_KEY` | JWT secret | auto-generated |
| `JWT_EXPIRES_IN` | Время жизни токена | `4w` |

### OAuth/OIDC

**Общие:**
```bash
ENABLE_OAUTH_SIGNUP=true
OAUTH_MERGE_ACCOUNTS_BY_EMAIL=true
OAUTH_PROVIDER_NAME=My SSO
OAUTH_SCOPES=openid email profile
```

**Google:**
```bash
GOOGLE_CLIENT_ID=xxx.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=xxx
```

**Microsoft:**
```bash
MICROSOFT_CLIENT_ID=xxx
MICROSOFT_CLIENT_SECRET=xxx
MICROSOFT_CLIENT_TENANT_ID=xxx
```

**GitHub:**
```bash
GITHUB_CLIENT_ID=xxx
GITHUB_CLIENT_SECRET=xxx
```

**Generic OIDC:**
```bash
OAUTH_CLIENT_ID=xxx
OAUTH_CLIENT_SECRET=xxx
OPENID_PROVIDER_URL=https://auth.example.com/.well-known/openid-configuration
OPENID_REDIRECT_URI=https://webui.example.com/oauth/oidc/callback
```

**Group Management:**
```bash
ENABLE_OAUTH_GROUP_MANAGEMENT=true
OAUTH_GROUP_CLAIM=groups
OAUTH_ALLOWED_ROLES=users
OAUTH_ADMIN_ROLES=admins
```

### LDAP

```bash
ENABLE_LDAP=true
LDAP_SERVER_HOST=ldap.example.com
LDAP_SERVER_PORT=636
LDAP_USE_TLS=true

LDAP_APP_DN=cn=service,dc=example,dc=com
LDAP_APP_PASSWORD=secret

LDAP_SEARCH_BASE=ou=users,dc=example,dc=com
LDAP_SEARCH_FILTER=(&(objectClass=person)(sAMAccountName={input}))

LDAP_ATTRIBUTE_FOR_USERNAME=sAMAccountName
LDAP_ATTRIBUTE_FOR_MAIL=mail
```

### Trusted Header

```bash
WEBUI_AUTH_TRUSTED_EMAIL_HEADER=X-Auth-Email
WEBUI_AUTH_TRUSTED_NAME_HEADER=X-Auth-Name
```

### API Keys

```bash
ENABLE_API_KEYS=true
ENABLE_API_KEYS_ENDPOINT_RESTRICTIONS=true
API_KEYS_ALLOWED_ENDPOINTS=/api/v1/chat/completions
```

## LLM провайдеры

### Ollama

| Переменная | Описание | Default |
|-----------|----------|---------|
| `ENABLE_OLLAMA_API` | Включить Ollama | `True` |
| `OLLAMA_BASE_URL` | URL сервера | `http://localhost:11434` |
| `OLLAMA_API_KEY` | API ключ (опционально) | - |

### OpenAI

| Переменная | Описание | Default |
|-----------|----------|---------|
| `ENABLE_OPENAI_API` | Включить OpenAI | `True` |
| `OPENAI_API_BASE_URL` | Base URL | `https://api.openai.com/v1` |
| `OPENAI_API_KEY` | API ключ | - |

### Дополнительные провайдеры

```bash
# Anthropic
ANTHROPIC_API_KEY=sk-xxx

# Google Gemini
GEMINI_API_KEY=xxx

# Azure OpenAI
AZURE_OPENAI_ENDPOINT=https://xxx.openai.azure.com
AZURE_OPENAI_API_KEY=xxx
```

### Модели

| Переменная | Описание | Default |
|-----------|----------|---------|
| `DEFAULT_MODELS` | Модели по умолчанию | - |
| `DEFAULT_PINNED_MODELS` | Закрепленные модели | - |
| `BYPASS_MODEL_ACCESS_CONTROL` | Все модели для всех | `False` |

## RAG система

### Embedding

| Переменная | Описание | Default |
|-----------|----------|---------|
| `RAG_EMBEDDING_ENGINE` | Engine | `sentence-transformers` |
| `RAG_EMBEDDING_MODEL` | Модель | `all-MiniLM-L6-v2` |
| `RAG_EMBEDDING_MODEL_AUTO_UPDATE` | Авто-обновление | `True` |
| `RAG_EMBEDDING_BATCH_SIZE` | Batch size | `32` |

### Chunking

| Переменная | Описание | Default |
|-----------|----------|---------|
| `RAG_CHUNK_SIZE` | Размер chunk | `1500` |
| `RAG_CHUNK_OVERLAP` | Перекрытие | `100` |

### Search

| Переменная | Описание | Default |
|-----------|----------|---------|
| `RAG_TOP_K` | Количество результатов | `5` |
| `RAG_RELEVANCE_THRESHOLD` | Порог релевантности | `0.5` |
| `RAG_HYBRID_SEARCH` | Включить hybrid search | `False` |
| `RAG_RERANKING_MODEL` | Модель re-ranking | - |

### Web Search

| Переменная | Описание |
|-----------|----------|
| `ENABLE_RAG_WEB_SEARCH` | Включить веб-поиск |
| `RAG_WEB_SEARCH_ENGINE` | Провайдер поиска |
| `GOOGLE_PSE_API_KEY` | Google PSE ключ |
| `GOOGLE_PSE_ENGINE_ID` | Google PSE engine |
| `SEARX_URL` | URL Searx сервера |
| `BRAVE_SEARCH_API_KEY` | Brave API ключ |

## Features (Функции)

### Основные

| Переменная | Описание | Default |
|-----------|----------|---------|
| `ENABLE_CODE_EXECUTION` | Выполнение кода | `True` |
| `ENABLE_CODE_INTERPRETER` | Code interpreter | `True` |
| `ENABLE_TITLE_GENERATION` | Авто-заголовки чатов | `True` |
| `ENABLE_MESSAGE_RATING` | Рейтинг сообщений | `True` |

### Организация

| Переменная | Описание | Default |
|-----------|----------|---------|
| `ENABLE_FOLDERS` | Папки для чатов | `True` |
| `ENABLE_NOTES` | Заметки | `True` |
| `ENABLE_MEMORIES` | Долгосрочная память | `True` |
| `ENABLE_CHANNELS` | Каналы | `False` |

### Медиа

| Переменная | Описание | Default |
|-----------|----------|---------|
| `ENABLE_IMAGE_GENERATION` | Генерация изображений | `True` |
| `IMAGE_GENERATION_ENGINE` | Engine | `automatic1111` |
| `AUTOMATIC1111_BASE_URL` | URL A1111 | - |
| `COMFYUI_BASE_URL` | URL ComfyUI | - |

### Audio

| Переменная | Описание | Default |
|-----------|----------|---------|
| `AUDIO_STT_ENGINE` | Speech-to-text engine | `whisper` |
| `AUDIO_STT_MODEL` | STT модель | `base` |
| `AUDIO_TTS_ENGINE` | Text-to-speech engine | `openai` |

## Сеть и безопасность

### CORS

| Переменная | Описание | Default |
|-----------|----------|---------|
| `CORS_ALLOW_ORIGIN` | Разрешенные origins | `*` |

### Timeouts

| Переменная | Описание | Default |
|-----------|----------|---------|
| `AIOHTTP_CLIENT_TIMEOUT` | HTTP timeout (сек) | `300` |
| `AIOHTTP_CLIENT_SESSION_SSL` | SSL verification | `True` |

### Cookies

| Переменная | Описание | Default |
|-----------|----------|---------|
| `WEBUI_SESSION_COOKIE_SAME_SITE` | SameSite policy | `lax` |
| `WEBUI_SESSION_COOKIE_SECURE` | Secure flag | `False` |

## Admin настройки

| Переменная | Описание | Default |
|-----------|----------|---------|
| `WEBUI_ADMIN_EMAIL` | Email админа (авто-создание) | - |
| `WEBUI_ADMIN_PASSWORD` | Пароль админа | - |
| `ENABLE_ADMIN_EXPORT` | Разрешить экспорт | `True` |
| `ENABLE_ADMIN_CHAT_ACCESS` | Доступ к чатам | `True` |
| `SHOW_ADMIN_DETAILS` | Показывать админа | `True` |

## Масштабирование

| Переменная | Описание | Default |
|-----------|----------|---------|
| `UVICORN_WORKERS` | Количество workers | `1` |

**Важно:** При `UVICORN_WORKERS > 1`:
- Обязательно настроить `REDIS_URL`
- Миграции запускать на одном worker

## Cloud Storage

### S3

```bash
STORAGE_PROVIDER=s3
S3_ACCESS_KEY_ID=xxx
S3_SECRET_ACCESS_KEY=xxx
S3_BUCKET_NAME=open-webui
S3_REGION_NAME=us-east-1
S3_ENDPOINT_URL=https://s3.amazonaws.com  # или MinIO
```

### Google Cloud Storage

```bash
STORAGE_PROVIDER=gcs
GCS_BUCKET_NAME=open-webui
GOOGLE_APPLICATION_CREDENTIALS=/path/to/credentials.json
```

### Azure Blob

```bash
STORAGE_PROVIDER=azure
AZURE_STORAGE_CONNECTION_STRING=xxx
AZURE_STORAGE_CONTAINER_NAME=open-webui
```

## Offline режим

```bash
# Отключить все внешние запросы
OFFLINE_MODE=true

# Отключить проверку обновлений
ENABLE_VERSION_UPDATE_CHECK=false

# HuggingFace offline
HF_HUB_OFFLINE=true
```

## Persistent Config

Многие настройки можно изменить через Admin Panel, и они сохраняются в БД:

```bash
# Разрешить DB перезаписывать env vars
ENABLE_PERSISTENT_CONFIG=true

# Сбросить config при старте
RESET_CONFIG_ON_START=false
```

## Пример production конфигурации

```bash
# .env файл

# General
WEBUI_URL=https://ai.company.com
WEBUI_NAME=Company AI
ENV=prod

# Security
WEBUI_SECRET_KEY=your-very-long-secure-random-key-here
ENABLE_SIGNUP=false
DEFAULT_USER_ROLE=pending

# Database
DATABASE_URL=postgresql://user:pass@postgres:5432/openwebui
REDIS_URL=redis://redis:6379/0

# Vector DB
VECTOR_DB=pgvector
PGVECTOR_DB_URL=postgresql://user:pass@postgres:5432/vectors

# LLM
OLLAMA_BASE_URL=http://ollama:11434
OPENAI_API_KEY=sk-xxx

# OAuth
ENABLE_OAUTH_SIGNUP=true
OAUTH_CLIENT_ID=xxx
OAUTH_CLIENT_SECRET=xxx
OPENID_PROVIDER_URL=https://auth.company.com/.well-known/openid-configuration

# RAG
RAG_EMBEDDING_MODEL=BAAI/bge-base-en-v1.5
RAG_HYBRID_SEARCH=true
RAG_RERANKING_MODEL=cross-encoder/ms-marco-MiniLM-L-6-v2

# Scaling
UVICORN_WORKERS=4

# Monitoring
ENABLE_AUDIT_LOGS_FILE=true
AUDIT_LOG_LEVEL=REQUEST
```
