# Open WebUI - Полный анализ платформы

> Документация по результатам исследования репозитория [open-webui/open-webui](https://github.com/open-webui/open-webui)

## Обзор проекта

**Open WebUI** — это расширяемая, многофункциональная self-hosted AI-платформа с поддержкой работы в автономном режиме. Платформа обеспечивает взаимодействие с различными LLM провайдерами через единый интерфейс.

### Ключевые характеристики

| Параметр | Значение |
|----------|----------|
| GitHub Stars | 121k+ |
| Forks | 17k+ |
| Commits | 14,876+ |
| Лицензия | Open WebUI License |
| Версия | 0.7.2+ |

## Структура документации

| Документ | Описание |
|----------|----------|
| [01-architecture.md](./01-architecture.md) | Архитектура системы и структура проекта |
| [02-backend.md](./02-backend.md) | Backend: FastAPI, база данных, API endpoints |
| [03-frontend.md](./03-frontend.md) | Frontend: Svelte, компоненты, состояние |
| [04-authentication.md](./04-authentication.md) | Аутентификация: OAuth, LDAP, SSO, RBAC |
| [05-rag-system.md](./05-rag-system.md) | RAG: векторные БД, embedding, поиск |
| [06-plugins.md](./06-plugins.md) | Плагины: Functions, Tools, Pipelines |
| [07-configuration.md](./07-configuration.md) | Конфигурация и переменные окружения |
| [08-deployment.md](./08-deployment.md) | Развертывание: Docker, Kubernetes, pip |

## Основные возможности платформы

### 1. Интеграция с LLM провайдерами
- **Ollama** — локальные модели (Llama, Mistral, CodeLlama и др.)
- **OpenAI API** — GPT-4, GPT-3.5 и совместимые
- **Дополнительные провайдеры**: Anthropic, Google Gemini, Groq, Mistral AI, OpenRouter

### 2. RAG (Retrieval Augmented Generation)
- 9 поддерживаемых векторных баз данных
- Hybrid Search с BM25 и CrossEncoder re-ranking
- 15+ провайдеров веб-поиска
- Поддержка множества форматов документов

### 3. Мультимодальность
- Голосовые и видео звонки (STT/TTS)
- Генерация и редактирование изображений
- Обработка PDF, DOCX, XLSX, видео

### 4. Безопасность и управление
- Role-Based Access Control (RBAC)
- OAuth 2.0 / OIDC SSO
- LDAP/Active Directory
- SCIM 2.0 для автоматизации

### 5. Расширяемость
- Python Functions (Pipe, Filter, Action)
- Tools и MCP интеграция
- OpenAPI серверы
- Pipelines для пользовательских workflow

## Технологический стек

```
┌─────────────────────────────────────────────────────────────┐
│                        FRONTEND                              │
│  Svelte + TypeScript + Tailwind CSS + Vite                  │
│  PWA Support | i18n (50+ языков)                            │
├─────────────────────────────────────────────────────────────┤
│                        BACKEND                               │
│  Python 3.11+ | FastAPI | SQLAlchemy | Alembic              │
│  WebSocket (python-socketio) | Redis Sessions               │
├─────────────────────────────────────────────────────────────┤
│                       DATABASE                               │
│  SQLite (default) | PostgreSQL | Redis Cache                │
├─────────────────────────────────────────────────────────────┤
│                     VECTOR STORES                            │
│  ChromaDB | PGVector | Qdrant | Milvus | Elasticsearch      │
│  OpenSearch | Pinecone | Oracle 23ai | Weaviate             │
├─────────────────────────────────────────────────────────────┤
│                      LLM PROVIDERS                           │
│  Ollama | OpenAI | Anthropic | Google | Groq | Mistral      │
└─────────────────────────────────────────────────────────────┘
```

## Быстрый старт

### Docker (рекомендуется)
```bash
# Базовая установка
docker run -d -p 3000:8080 \
  -v open-webui:/app/backend/data \
  --name open-webui \
  ghcr.io/open-webui/open-webui:main

# С GPU поддержкой и встроенным Ollama
docker run -d -p 3000:8080 --gpus all \
  -v ollama:/root/.ollama \
  -v open-webui:/app/backend/data \
  --name open-webui \
  ghcr.io/open-webui/open-webui:ollama
```

### Python pip
```bash
pip install open-webui
open-webui serve
```

### Доступ
- Docker: `http://localhost:3000`
- Python: `http://localhost:8080`

> **Важно**: Первый зарегистрированный пользователь получает права администратора.

## Ключевые переменные окружения

| Переменная | Описание | По умолчанию |
|------------|----------|--------------|
| `WEBUI_URL` | Публичный URL приложения | `http://localhost:3000` |
| `WEBUI_SECRET_KEY` | Ключ шифрования JWT | - |
| `OLLAMA_BASE_URL` | URL Ollama сервера | `http://localhost:11434` |
| `OPENAI_API_KEY` | API ключ OpenAI | - |
| `DATABASE_URL` | Строка подключения к БД | SQLite |
| `VECTOR_DB` | Векторная БД | `chroma` |
| `ENABLE_OAUTH_SIGNUP` | Разрешить OAuth регистрацию | `False` |

## Что важно для нашей платформы

### Преимущества для адаптации
1. **Модульная архитектура** — легко расширять и модифицировать
2. **Множество интеграций** — готовая поддержка основных LLM
3. **Система плагинов** — Python Functions для кастомизации
4. **RAG из коробки** — готовая система работы с документами
5. **Enterprise-ready** — RBAC, SSO, аудит логи
6. **Активное сообщество** — регулярные обновления

### Потенциальные точки кастомизации
1. **Branding** — изменение UI/UX под наши нужды
2. **Интеграции** — добавление собственных LLM провайдеров
3. **Functions** — разработка специфичных плагинов
4. **RAG pipeline** — настройка под наши данные
5. **Auth** — интеграция с нашей системой аутентификации

## Лицензирование

Open WebUI использует собственную лицензию с требованием сохранения брендинга "Open WebUI". При форке необходимо:
- Сохранить ссылки на оригинальный проект
- Соблюдать условия использования
- Проверить совместимость с нашими требованиями

---

**Дата анализа**: Январь 2025
**Версия Open WebUI**: 0.7.2+
**Источник**: https://github.com/open-webui/open-webui
