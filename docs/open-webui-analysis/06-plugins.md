# Плагины и расширения

## Обзор системы расширений

Open WebUI предоставляет несколько способов расширения функциональности:

1. **Functions** — Python-плагины внутри платформы
2. **Tools** — Инструменты для LLM (function calling)
3. **MCP** — Model Context Protocol серверы
4. **OpenAPI** — Внешние REST API
5. **Pipelines** — Workflow обработки

## Functions

### Типы Functions

| Тип | Назначение | Пример |
|-----|-----------|--------|
| **Pipe** | Создание кастомных моделей/агентов | Multi-model routing |
| **Filter** | Модификация input/output | Content moderation |
| **Action** | Кнопки в интерфейсе | Quick actions |

### Pipe Function

Создает виртуальную "модель" в списке моделей.

```python
"""
title: Custom Agent
author: Developer
version: 1.0.0
"""

from pydantic import BaseModel
from typing import Generator, Iterator

class Pipe:
    class Valves(BaseModel):
        """Настраиваемые параметры"""
        api_key: str = ""
        temperature: float = 0.7

    def __init__(self):
        self.valves = self.Valves()
        self.type = "manifold"  # или "pipe" для single model

    def pipes(self) -> list[dict]:
        """Список моделей (для manifold)"""
        return [
            {"id": "agent-v1", "name": "Agent v1"},
            {"id": "agent-v2", "name": "Agent v2"}
        ]

    def pipe(
        self,
        body: dict,
        __user__: dict,
        __event_emitter__: callable
    ) -> Generator[str, None, None]:
        """Основная логика обработки"""
        messages = body.get("messages", [])
        model_id = body.get("model", "")

        # Emit status
        await __event_emitter__({
            "type": "status",
            "data": {"description": "Processing..."}
        })

        # Process and stream response
        for chunk in process_with_llm(messages):
            yield chunk

        # Emit completion
        await __event_emitter__({
            "type": "status",
            "data": {"description": "Done", "done": True}
        })
```

### Filter Function

Модифицирует данные до/после LLM.

```python
"""
title: Content Filter
author: Developer
version: 1.0.0
"""

from pydantic import BaseModel
from typing import Optional

class Filter:
    class Valves(BaseModel):
        priority: int = 0
        blocked_words: str = "spam,scam"

    def __init__(self):
        self.valves = self.Valves()

    def inlet(
        self,
        body: dict,
        __user__: dict
    ) -> dict:
        """Модификация входящего запроса"""
        messages = body.get("messages", [])

        # Проверка на запрещенные слова
        blocked = self.valves.blocked_words.split(",")
        for msg in messages:
            content = msg.get("content", "").lower()
            for word in blocked:
                if word in content:
                    raise Exception(f"Blocked content detected: {word}")

        return body

    def outlet(
        self,
        body: dict,
        __user__: dict
    ) -> dict:
        """Модификация ответа"""
        messages = body.get("messages", [])

        # Добавить disclaimer
        if messages:
            messages[-1]["content"] += "\n\n---\n*AI-generated response*"

        return body
```

### Action Function

Добавляет кнопки к сообщениям.

```python
"""
title: Summarize Action
author: Developer
version: 1.0.0
"""

from pydantic import BaseModel

class Action:
    class Valves(BaseModel):
        pass

    def __init__(self):
        self.valves = self.Valves()

    def action(
        self,
        body: dict,
        __user__: dict,
        __event_emitter__: callable,
        __id__: str
    ) -> dict:
        """Выполнение действия"""
        message_id = body.get("id")
        content = body.get("content", "")

        # Генерация summary
        summary = generate_summary(content)

        # Emit результат
        await __event_emitter__({
            "type": "message",
            "data": {"content": f"**Summary:**\n{summary}"}
        })

        return {"status": "success"}
```

### Valves (Настройки)

```python
class Valves(BaseModel):
    """Публичные настройки (admin)"""
    api_key: str = Field(default="", description="API Key")
    max_tokens: int = Field(default=1000, description="Max tokens")

class UserValves(BaseModel):
    """Пользовательские настройки"""
    language: str = Field(default="en", description="Response language")
```

### Event Emitter

```python
# Status updates
await __event_emitter__({
    "type": "status",
    "data": {
        "description": "Processing step 1...",
        "done": False
    }
})

# Citations
await __event_emitter__({
    "type": "citation",
    "data": {
        "source": "document.pdf",
        "content": "Relevant excerpt..."
    }
})

# Messages
await __event_emitter__({
    "type": "message",
    "data": {"content": "Additional response..."}
})
```

## Tools

### Обзор

Tools позволяют LLM вызывать внешние функции (function calling).

### Типы Tools

| Тип | Описание |
|-----|----------|
| **Native** | Встроенные (search, RAG) |
| **Workspace** | Python-скрипты |
| **MCP** | External servers |
| **OpenAPI** | REST APIs |

### Создание Workspace Tool

```python
"""
title: Weather Tool
author: Developer
version: 1.0.0
"""

import requests
from pydantic import BaseModel, Field

class Tools:
    class Valves(BaseModel):
        api_key: str = Field(default="", description="Weather API key")

    def __init__(self):
        self.valves = self.Valves()

    def get_weather(
        self,
        city: str = Field(..., description="City name")
    ) -> str:
        """
        Get current weather for a city.

        Args:
            city: The name of the city

        Returns:
            Weather information as string
        """
        response = requests.get(
            f"https://api.weather.com/current?city={city}",
            headers={"Authorization": self.valves.api_key}
        )
        data = response.json()
        return f"Weather in {city}: {data['temp']}°C, {data['condition']}"

    def get_forecast(
        self,
        city: str,
        days: int = Field(default=3, description="Number of days")
    ) -> str:
        """Get weather forecast."""
        # Implementation
        pass
```

### Tool Modes

**Default Mode:**
- Работает с любыми моделями
- Использует prompt injection
- Может быть медленнее

**Native Mode (Agentic):**
- Требует поддержку function calling
- Быстрее и надежнее
- Поддержка цепочек вызовов

```bash
# Включить native mode
TOOLS_FUNCTION_CALLING_NATIVE=true
```

## MCP (Model Context Protocol)

### Обзор

MCP — открытый протокол для подключения внешних серверов контекста.

### Конфигурация

```json
// config.json
{
    "mcp_servers": [
        {
            "name": "filesystem",
            "command": "npx",
            "args": ["-y", "@modelcontextprotocol/server-filesystem", "/data"]
        },
        {
            "name": "github",
            "command": "npx",
            "args": ["-y", "@modelcontextprotocol/server-github"],
            "env": {
                "GITHUB_TOKEN": "your-token"
            }
        }
    ]
}
```

### Доступные MCP серверы

| Сервер | Назначение |
|--------|-----------|
| `server-filesystem` | Доступ к файловой системе |
| `server-github` | GitHub API |
| `server-slack` | Slack интеграция |
| `server-postgres` | PostgreSQL queries |
| `server-brave-search` | Web search |

### Создание MCP сервера

```python
from mcp import Server, Tool

server = Server("my-server")

@server.tool()
def search_database(query: str) -> str:
    """Search the internal database."""
    results = db.search(query)
    return format_results(results)

if __name__ == "__main__":
    server.run()
```

## OpenAPI Integration

### Подключение OpenAPI сервера

```yaml
# Admin Panel → Settings → Connections → OpenAPI Servers

URL: https://api.example.com/openapi.json
API Key: your-api-key
```

### Пример OpenAPI spec

```yaml
openapi: 3.0.0
info:
  title: Custom API
  version: 1.0.0

paths:
  /search:
    post:
      operationId: search
      summary: Search documents
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                query:
                  type: string
      responses:
        200:
          description: Search results
```

## Pipelines

### Обзор

Pipelines — отдельный сервис для сложных workflow обработки.

### Архитектура

```
┌────────────┐     ┌────────────┐     ┌────────────┐
│ Open WebUI │────▶│  Pipeline  │────▶│    LLM     │
│            │◀────│   Server   │◀────│  Provider  │
└────────────┘     └────────────┘     └────────────┘
                         │
                   ┌─────┴─────┐
                   │  Custom   │
                   │  Logic    │
                   └───────────┘
```

### Запуск Pipeline сервера

```bash
# Docker
docker run -d -p 9099:9099 \
    -v pipelines:/app/pipelines \
    ghcr.io/open-webui/pipelines:main

# Python
pip install open-webui-pipelines
pipelines serve
```

### Подключение к Open WebUI

```bash
PIPELINES_URL=http://pipelines:9099
```

### Пример Pipeline

```python
"""
title: RAG Enhancement Pipeline
version: 1.0.0
"""

from typing import Generator
import chromadb

class Pipeline:
    def __init__(self):
        self.client = chromadb.Client()
        self.collection = self.client.get_collection("knowledge")

    def pipe(
        self,
        user_message: str,
        model_id: str,
        messages: list,
        body: dict
    ) -> Generator[str, None, None]:
        # RAG retrieval
        results = self.collection.query(
            query_texts=[user_message],
            n_results=5
        )

        # Augment context
        context = "\n".join(results["documents"][0])
        augmented_messages = messages.copy()
        augmented_messages[-1]["content"] = f"""
Context:
{context}

Question: {user_message}
"""

        # Forward to LLM
        response = call_llm(model_id, augmented_messages)

        for chunk in response:
            yield chunk
```

## Управление плагинами

### Установка

1. **Community Library**
   - Admin Panel → Workspace → Functions
   - Browse и Install

2. **Ручной импорт**
   - Создать файл в Workspace
   - Скопировать код

### Активация

```python
# Functions
Admin Panel → Workspace → Functions → Enable

# Привязка к модели
Admin Panel → Workspace → Models → Select Model → Functions
```

### Права доступа

```bash
# Разрешить пользователям создавать tools
USER_PERMISSIONS_WORKSPACE_TOOLS=true

# Только для admin
USER_PERMISSIONS_WORKSPACE_TOOLS=false
```

## Best Practices

### Безопасность

1. **Валидация input**
   ```python
   def inlet(self, body, __user__):
       if len(body.get("messages", [])) > 100:
           raise ValueError("Too many messages")
       return body
   ```

2. **Ограничение ресурсов**
   ```python
   import resource
   resource.setrlimit(resource.RLIMIT_AS, (1024*1024*512, -1))  # 512MB
   ```

3. **Sandbox execution**
   - Использовать RestrictedPython для user code
   - Не давать доступ к fs без необходимости

### Производительность

1. **Кэширование**
   ```python
   from functools import lru_cache

   @lru_cache(maxsize=100)
   def expensive_operation(query: str):
       return process(query)
   ```

2. **Async где возможно**
   ```python
   async def pipe(self, body, ...):
       result = await async_api_call()
       return result
   ```

### Документирование

```python
"""
title: My Function
description: Detailed description of what it does
author: Your Name
author_url: https://github.com/username
version: 1.0.0
license: MIT
required_open_webui_version: 0.7.0
"""
```

## Примеры использования

### Multi-Model Router

```python
class Pipe:
    def pipe(self, body, __user__, __event_emitter__):
        query = body["messages"][-1]["content"]

        # Route based on query type
        if "code" in query.lower():
            model = "deepseek-coder"
        elif "image" in query.lower():
            model = "llava"
        else:
            model = "llama3"

        # Forward to selected model
        yield from call_model(model, body)
```

### Content Moderation

```python
class Filter:
    def inlet(self, body, __user__):
        content = body["messages"][-1]["content"]

        # Check with moderation API
        if is_harmful(content):
            raise Exception("Content violates policy")

        return body
```

### Translation Post-processor

```python
class Filter:
    def outlet(self, body, __user__):
        if __user__.get("settings", {}).get("translate_to"):
            lang = __user__["settings"]["translate_to"]
            content = body["messages"][-1]["content"]
            body["messages"][-1]["content"] = translate(content, lang)

        return body
```
