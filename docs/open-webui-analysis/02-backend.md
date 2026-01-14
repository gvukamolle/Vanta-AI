# Backend - FastAPI приложение

## Обзор

Backend Open WebUI построен на **FastAPI** — современном асинхронном Python framework с автоматической генерацией OpenAPI документации.

## Технологический стек

### Core Framework
| Компонент | Библиотека | Версия |
|-----------|-----------|--------|
| Web Framework | FastAPI | 0.128.0 |
| ASGI Server | Uvicorn | 0.40.0 |
| Validation | Pydantic | 2.12.5 |
| ORM | SQLAlchemy | 2.0.45 |
| Migrations | Alembic | 1.17.2 |

### Authentication
| Компонент | Библиотека |
|-----------|-----------|
| JWT | PyJWT, python-jose |
| OAuth/OIDC | authlib |
| Password Hashing | bcrypt, argon2-cffi |
| LDAP | ldap3 |

### Real-time
| Компонент | Библиотека |
|-----------|-----------|
| WebSocket | python-socketio |
| Sessions | starsessions[redis] |

### AI/ML
| Компонент | Библиотека |
|-----------|-----------|
| LLM Clients | openai, anthropic, google-genai |
| Orchestration | langchain, langchain-community |
| Embeddings | sentence-transformers |
| Tokenization | tiktoken |
| Speech | faster-whisper |

### Data Processing
| Компонент | Библиотека |
|-----------|-----------|
| PDF | pypdf, fpdf2, pdfjs |
| Office | python-pptx, docx2txt, openpyxl |
| Unstructured | unstructured |
| OCR | rapidocr-onnxruntime |

## Структура backend/open_webui/

```
open_webui/
├── main.py              # FastAPI app initialization
├── config.py            # Configuration management
├── constants.py         # Global constants
├── env.py               # Environment variables
├── functions.py         # Python Functions runtime
├── tasks.py             # Background tasks (APScheduler)
├── alembic.ini          # DB migrations config
│
├── routers/             # API endpoints (25 modules)
├── models/              # SQLAlchemy ORM (18 entities)
├── migrations/          # Alembic migrations
├── retrieval/           # RAG implementation
├── socket/              # WebSocket handlers
├── storage/             # Cloud storage (S3, GCS, Azure)
├── utils/               # Helper functions
├── tools/               # Built-in tools
├── internal/            # Internal utilities
└── test/                # Unit tests
```

## API Роутеры (25 модулей)

### Основные endpoints

| Роутер | Prefix | Описание |
|--------|--------|----------|
| `auths.py` | `/auths` | Регистрация, логин, JWT |
| `users.py` | `/users` | CRUD пользователей |
| `chats.py` | `/chats` | Управление чатами |
| `messages.py` | `/messages` | Сообщения в чатах |
| `models.py` | `/models` | Конфигурация LLM моделей |

### LLM интеграции

| Роутер | Prefix | Описание |
|--------|--------|----------|
| `ollama.py` | `/ollama` | Ollama API proxy |
| `openai.py` | `/openai` | OpenAI-compatible API |
| `pipelines.py` | `/pipelines` | Pipeline management |

### Контент и данные

| Роутер | Prefix | Описание |
|--------|--------|----------|
| `files.py` | `/files` | Upload/download файлов |
| `folders.py` | `/folders` | Организация файлов |
| `knowledge.py` | `/knowledge` | Knowledge bases |
| `retrieval.py` | `/retrieval` | RAG queries |
| `memories.py` | `/memories` | Long-term memory |

### Расширения

| Роутер | Prefix | Описание |
|--------|--------|----------|
| `functions.py` | `/functions` | Python Functions CRUD |
| `tools.py` | `/tools` | Tools management |
| `prompts.py` | `/prompts` | Prompt templates |

### Медиа

| Роутер | Prefix | Описание |
|--------|--------|----------|
| `audio.py` | `/audio` | STT/TTS endpoints |
| `images.py` | `/images` | Image generation |

### Администрирование

| Роутер | Prefix | Описание |
|--------|--------|----------|
| `configs.py` | `/configs` | System configuration |
| `groups.py` | `/groups` | User groups |
| `channels.py` | `/channels` | Communication channels |
| `evaluations.py` | `/evaluations` | Model evaluation |
| `scim.py` | `/scim` | SCIM 2.0 protocol |
| `tasks.py` | `/tasks` | Background tasks |

## Модели данных (ORM)

### Основные сущности

```python
# users.py
class User:
    id: str (UUID)
    email: str (unique)
    name: str
    role: str  # pending, user, admin
    profile_image_url: str
    api_key: str
    settings: JSON
    created_at: datetime
    updated_at: datetime

# auths.py
class Auth:
    id: str (UUID)
    email: str
    password: str (hashed)
    active: bool

# chats.py
class Chat:
    id: str (UUID)
    user_id: str (FK -> User)
    title: str
    chat: JSON  # messages, settings
    share_id: str
    archived: bool
    pinned: bool
    folder_id: str (FK -> Folder)
    created_at: datetime
    updated_at: datetime

# messages.py
class Message:
    id: str (UUID)
    chat_id: str (FK -> Chat)
    user_id: str (FK -> User)
    content: JSON
    created_at: datetime
```

### Knowledge & RAG

```python
# knowledge.py
class Knowledge:
    id: str (UUID)
    user_id: str (FK -> User)
    name: str
    description: str
    data: JSON  # files, settings
    created_at: datetime
    updated_at: datetime

# files.py
class File:
    id: str (UUID)
    user_id: str (FK -> User)
    filename: str
    path: str
    meta: JSON  # size, type, etc.
    hash: str
    created_at: datetime

# memories.py
class Memory:
    id: str (UUID)
    user_id: str (FK -> User)
    content: str
    created_at: datetime
```

### Functions & Tools

```python
# functions.py
class Function:
    id: str (UUID)
    user_id: str (FK -> User)
    name: str
    type: str  # pipe, filter, action
    content: str  # Python code
    meta: JSON
    is_active: bool
    is_global: bool
    created_at: datetime
    updated_at: datetime

# tools.py
class Tool:
    id: str (UUID)
    user_id: str (FK -> User)
    name: str
    content: str  # Python code
    specs: JSON  # OpenAPI spec
    meta: JSON
    created_at: datetime
    updated_at: datetime

# prompts.py
class Prompt:
    id: str (UUID)
    user_id: str (FK -> User)
    command: str  # /command trigger
    title: str
    content: str  # Prompt template
    created_at: datetime
```

### Сессии и OAuth

```python
# oauth_sessions.py
class OAuthSession:
    id: str (UUID)
    user_id: str (FK -> User)
    provider: str
    provider_user_id: str
    access_token: str (encrypted)
    refresh_token: str (encrypted)
    expires_at: datetime
    created_at: datetime
```

## Конфигурация (config.py)

### Основные параметры

```python
# Database
DATABASE_URL = env("DATABASE_URL", "sqlite:///./data/webui.db")
DATA_DIR = env("DATA_DIR", "./data")

# Authentication
WEBUI_AUTH = env_bool("WEBUI_AUTH", True)
WEBUI_SECRET_KEY = env("WEBUI_SECRET_KEY", generate_key())
JWT_EXPIRES_IN = env("JWT_EXPIRES_IN", "4w")

# LLM Providers
OLLAMA_BASE_URL = env("OLLAMA_BASE_URL", "http://localhost:11434")
OPENAI_API_BASE_URL = env("OPENAI_API_BASE_URL", "https://api.openai.com/v1")
OPENAI_API_KEY = env("OPENAI_API_KEY", "")

# Features
ENABLE_SIGNUP = env_bool("ENABLE_SIGNUP", True)
ENABLE_API_KEYS = env_bool("ENABLE_API_KEYS", False)
ENABLE_OAUTH_SIGNUP = env_bool("ENABLE_OAUTH_SIGNUP", False)

# RAG
VECTOR_DB = env("VECTOR_DB", "chroma")
CHROMA_HTTP_HOST = env("CHROMA_HTTP_HOST", "")
```

### Persistent Config

Многие настройки сохраняются в БД и могут быть изменены через Admin Panel:

```python
# PersistentConfig fields
WEBUI_NAME = PersistentConfig("WEBUI_NAME", "Open WebUI")
DEFAULT_MODELS = PersistentConfig("DEFAULT_MODELS", "")
RAG_EMBEDDING_MODEL = PersistentConfig("RAG_EMBEDDING_MODEL", "all-MiniLM-L6-v2")
```

## WebSocket (Socket.IO)

### События

```python
# socket/main.py

# Server -> Client events
@sio.event
async def chat_response(sid, data):
    """Streaming LLM response"""
    pass

@sio.event
async def notification(sid, data):
    """System notifications"""
    pass

# Client -> Server events
@sio.on("chat_message")
async def handle_message(sid, data):
    """Process chat message"""
    pass

@sio.on("typing")
async def handle_typing(sid, data):
    """Typing indicator"""
    pass
```

### Аутентификация WebSocket

```python
@sio.event
async def connect(sid, environ, auth):
    """Validate JWT on connect"""
    token = auth.get("token")
    user = validate_token(token)
    if not user:
        raise ConnectionRefusedError("Invalid token")
    await sio.save_session(sid, {"user_id": user.id})
```

## Background Tasks

### APScheduler

```python
# tasks.py
from apscheduler.schedulers.asyncio import AsyncIOScheduler

scheduler = AsyncIOScheduler()

@scheduler.scheduled_job("interval", hours=24)
async def cleanup_expired_sessions():
    """Remove expired sessions"""
    pass

@scheduler.scheduled_job("interval", minutes=30)
async def update_model_cache():
    """Refresh model list from providers"""
    pass
```

## Миграции (Alembic)

### Создание миграции

```bash
cd backend
alembic revision --autogenerate -m "Add new field"
alembic upgrade head
```

### Структура миграций

```
migrations/
├── env.py              # Alembic environment
├── script.py.mako      # Migration template
└── versions/           # Migration files
    ├── 001_initial.py
    ├── 002_add_folders.py
    └── ...
```

## API Примеры

### Authentication

```python
# POST /auths/signin
{
    "email": "user@example.com",
    "password": "secret"
}

# Response
{
    "token": "eyJ...",
    "token_type": "bearer",
    "user": {
        "id": "uuid",
        "email": "user@example.com",
        "name": "User",
        "role": "user"
    }
}
```

### Chat

```python
# POST /chats/new
{
    "chat": {
        "title": "New Chat",
        "messages": []
    }
}

# POST /ollama/api/chat (streaming)
{
    "model": "llama2",
    "messages": [
        {"role": "user", "content": "Hello!"}
    ],
    "stream": true
}
```

### RAG

```python
# POST /retrieval/query
{
    "collection_name": "my_knowledge",
    "query": "What is machine learning?",
    "k": 5,
    "r": 0.5
}

# Response
{
    "results": [
        {
            "content": "Machine learning is...",
            "metadata": {"source": "doc.pdf", "page": 1},
            "score": 0.89
        }
    ]
}
```

## Расширение Backend

### Добавление нового роутера

```python
# routers/custom.py
from fastapi import APIRouter, Depends
from open_webui.utils.auth import get_current_user

router = APIRouter()

@router.get("/custom/endpoint")
async def custom_endpoint(user = Depends(get_current_user)):
    return {"message": "Hello from custom endpoint"}

# main.py
from open_webui.routers import custom
app.include_router(custom.router, prefix="/api/v1", tags=["custom"])
```

### Добавление новой модели

```python
# models/custom.py
from sqlalchemy import Column, String, DateTime
from open_webui.internal.db import Base

class CustomModel(Base):
    __tablename__ = "custom"

    id = Column(String, primary_key=True)
    name = Column(String)
    created_at = Column(DateTime, default=datetime.utcnow)
```

## Тестирование

```bash
# Запуск тестов
cd backend
pytest

# С coverage
pytest --cov=open_webui

# Конкретный модуль
pytest test/test_auths.py -v
```
