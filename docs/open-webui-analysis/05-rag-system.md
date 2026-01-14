# RAG (Retrieval Augmented Generation)

## Обзор

RAG в Open WebUI позволяет обогащать ответы LLM контекстом из документов, веб-страниц и баз знаний. Система поддерживает множество векторных хранилищ и настраиваемые параметры retrieval.

## Архитектура RAG

```
┌─────────────────────────────────────────────────────────────┐
│                    DOCUMENT INGESTION                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │   PDF    │  │   DOCX   │  │   Web    │  │  YouTube │    │
│  │ Upload   │  │  Upload  │  │  Scrape  │  │Transcript│    │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘    │
│       └─────────────┴──────┬──────┴─────────────┘           │
│                            ▼                                 │
│                  ┌─────────────────┐                        │
│                  │ Text Extraction │                        │
│                  └────────┬────────┘                        │
│                           ▼                                  │
│                  ┌─────────────────┐                        │
│                  │    Chunking     │                        │
│                  │  (configurable) │                        │
│                  └────────┬────────┘                        │
│                           ▼                                  │
│                  ┌─────────────────┐                        │
│                  │   Embedding     │                        │
│                  │  (local/API)    │                        │
│                  └────────┬────────┘                        │
│                           ▼                                  │
│                  ┌─────────────────┐                        │
│                  │  Vector Store   │                        │
│                  └─────────────────┘                        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                     QUERY PROCESSING                         │
│                                                              │
│  User Query ──▶ Embedding ──▶ Similarity Search             │
│                                      │                       │
│                              ┌───────▼───────┐              │
│                              │  Top-K Docs   │              │
│                              └───────┬───────┘              │
│                                      │                       │
│                              ┌───────▼───────┐              │
│                              │  Re-ranking   │              │
│                              │ (optional)    │              │
│                              └───────┬───────┘              │
│                                      │                       │
│                              ┌───────▼───────┐              │
│                              │   Context     │              │
│                              │  Assembly     │              │
│                              └───────┬───────┘              │
│                                      │                       │
│  LLM Response ◀── LLM Generation ◀───┘                      │
└─────────────────────────────────────────────────────────────┘
```

## Поддерживаемые векторные БД

### Конфигурация

| БД | `VECTOR_DB` | Описание |
|----|-------------|----------|
| ChromaDB | `chroma` | Default, embedded |
| PostgreSQL | `pgvector` | PGVector extension |
| Qdrant | `qdrant` | Cloud-native |
| Milvus | `milvus` | Distributed |
| Elasticsearch | `elasticsearch` | Full-text + vector |
| OpenSearch | `opensearch` | AWS-compatible |
| Pinecone | `pinecone` | Managed cloud |
| Weaviate | `weaviate` | Graph + vector |
| Oracle 23ai | `oracle23ai` | Enterprise |

### ChromaDB (Default)

```bash
# Embedded (default)
VECTOR_DB=chroma

# External server
CHROMA_HTTP_HOST=chroma-server
CHROMA_HTTP_PORT=8000

# Authentication
CHROMA_CLIENT_AUTH_PROVIDER=token
CHROMA_CLIENT_AUTH_CREDENTIALS=your-token
```

### PostgreSQL + PGVector

```bash
VECTOR_DB=pgvector
PGVECTOR_DB_URL=postgresql://user:pass@localhost:5432/openwebui

# Index method
PGVECTOR_INDEX_METHOD=hnsw  # или ivfflat
```

### Qdrant

```bash
VECTOR_DB=qdrant
QDRANT_URI=http://qdrant:6333
QDRANT_API_KEY=your-api-key  # optional
```

### Milvus

```bash
VECTOR_DB=milvus
MILVUS_URI=http://milvus:19530

# Index configuration
MILVUS_INDEX_TYPE=HNSW  # или IVF_FLAT, etc.
MILVUS_METRIC_TYPE=COSINE  # или L2, IP
```

### Elasticsearch

```bash
VECTOR_DB=elasticsearch
ELASTICSEARCH_URL=https://elasticsearch:9200
ELASTICSEARCH_USERNAME=elastic
ELASTICSEARCH_PASSWORD=your-password
ELASTICSEARCH_SSL_VERIFY=true
```

## Embedding модели

### Локальные модели

```bash
# Sentence Transformers (default)
RAG_EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2

# Альтернативы
RAG_EMBEDDING_MODEL=sentence-transformers/all-mpnet-base-v2
RAG_EMBEDDING_MODEL=BAAI/bge-base-en-v1.5
RAG_EMBEDDING_MODEL=intfloat/multilingual-e5-base  # Multilingual
```

### Ollama Embeddings

```bash
RAG_EMBEDDING_ENGINE=ollama
RAG_EMBEDDING_MODEL=nomic-embed-text
OLLAMA_BASE_URL=http://ollama:11434
```

### OpenAI Embeddings

```bash
RAG_EMBEDDING_ENGINE=openai
RAG_EMBEDDING_MODEL=text-embedding-3-small
OPENAI_API_KEY=your-api-key
```

### Настройки моделей

```bash
# Автообновление моделей
RAG_EMBEDDING_MODEL_AUTO_UPDATE=true

# Доверять remote code (осторожно!)
RAG_EMBEDDING_MODEL_TRUST_REMOTE_CODE=false

# Batch size
RAG_EMBEDDING_BATCH_SIZE=32
```

## Chunking (Разделение документов)

### Параметры

| Параметр | Описание | Default |
|----------|----------|---------|
| Chunk Size | Максимум символов в chunk | 1500 |
| Chunk Overlap | Перекрытие между chunks | 100 |
| Min Chunk Size | Минимальный размер (объединение) | 100 |

### Настройка через Admin Panel

```
Admin Panel → Settings → Documents
├── Chunk Size: 1500
├── Chunk Overlap: 100
└── Chunk Min Size Target: 100
```

### Рекомендации

| Use Case | Chunk Size | Overlap |
|----------|-----------|---------|
| Общие документы | 500-1000 | 50-100 |
| Технические доки | 1000-2000 | 100-200 |
| Код | 300-500 | 50 |
| Веб-страницы | 2000+ | 200 |

## Поиск и Retrieval

### Similarity Search

```python
# API: POST /retrieval/query
{
    "collection_name": "knowledge_base",
    "query": "How does machine learning work?",
    "k": 5,           # Top-K results
    "r": 0.5          # Relevance threshold (0-1)
}
```

### Hybrid Search

Комбинация semantic search (embeddings) и keyword search (BM25).

```bash
# Включить hybrid search
RAG_HYBRID_SEARCH=true
```

**Как работает:**
1. **Dense Search** — семантический поиск по embeddings
2. **Sparse Search** — BM25 keyword matching
3. **Fusion** — объединение результатов с весами

### Re-ranking

Улучшение релевантности через CrossEncoder.

```bash
# Включить re-ranking
RAG_RERANKING_MODEL=cross-encoder/ms-marco-MiniLM-L-6-v2

# Альтернативы
RAG_RERANKING_MODEL=BAAI/bge-reranker-base
RAG_RERANKING_MODEL=cross-encoder/ms-marco-TinyBERT-L-2-v2  # Faster
```

## Web Search Integration

### Поддерживаемые провайдеры

| Провайдер | Переменные |
|-----------|-----------|
| Google PSE | `GOOGLE_PSE_API_KEY`, `GOOGLE_PSE_ENGINE_ID` |
| Bing | `BING_SEARCH_V7_SUBSCRIPTION_KEY` |
| DuckDuckGo | `ENABLE_RAG_WEB_SEARCH_DUCKDUCKGO=true` |
| Brave | `BRAVE_SEARCH_API_KEY` |
| Searx | `SEARX_URL` |
| Serper | `SERPER_API_KEY` |
| Tavily | `TAVILY_API_KEY` |

### Конфигурация Google

```bash
ENABLE_RAG_WEB_SEARCH=true
RAG_WEB_SEARCH_ENGINE=google_pse
GOOGLE_PSE_API_KEY=your-api-key
GOOGLE_PSE_ENGINE_ID=your-engine-id
```

### Конфигурация Searx (Self-hosted)

```bash
ENABLE_RAG_WEB_SEARCH=true
RAG_WEB_SEARCH_ENGINE=searx
SEARX_URL=http://searx:8080
```

### Использование

В чате используйте префикс `#` для веб-поиска:
```
# search: latest AI news 2024
```

## Knowledge Bases

### Создание базы знаний

```python
# POST /knowledge/create
{
    "name": "Company Docs",
    "description": "Internal documentation",
    "files": ["file_id_1", "file_id_2"]
}
```

### Привязка к чату

```python
# В настройках чата
{
    "knowledge_bases": ["kb_id_1", "kb_id_2"],
    "rag_template": "Use the following context...",
    "rag_k": 5,
    "rag_r": 0.5
}
```

## RAG Templates

### Default Template

```
Use the following context as your learned knowledge, inside <context></context> XML tags.

<context>
{context}
</context>

When answering, consider the context information first. If you cannot find the answer in the context, use your general knowledge.

User question: {query}
```

### Кастомизация

```bash
# Через переменную окружения
RAG_TEMPLATE="Based on the following information:\n\n{context}\n\nAnswer: {query}"
```

## Оптимизация производительности

### KV Cache (Prompt Caching)

```bash
# Inject RAG context в system message для кэширования
RAG_SYSTEM_CONTEXT=true
```

**Эффект:**
- Контекст кэшируется на стороне LLM провайдера
- Быстрые follow-up вопросы по тем же документам
- Снижение latency и costs

### Context Length

```bash
# Для веб-поиска рекомендуется увеличить
RAG_TOP_K=10
RAG_CONTEXT_LENGTH=8192  # Default 2048
```

### Batch Processing

```bash
# Увеличить batch size для больших документов
RAG_EMBEDDING_BATCH_SIZE=64
```

## Поддерживаемые форматы документов

### Текстовые

| Формат | Библиотека |
|--------|-----------|
| PDF | pypdf, pdfjs-dist |
| DOCX | docx2txt, python-docx |
| PPTX | python-pptx |
| XLSX | openpyxl, pandas |
| TXT | built-in |
| Markdown | built-in |
| HTML | beautifulsoup |

### Медиа

| Формат | Описание |
|--------|----------|
| YouTube | Извлечение транскриптов |
| Видео | Через whisper (STT) |
| Аудио | Через whisper (STT) |
| Изображения | OCR (rapidocr) |

### Специальные

| Формат | Описание |
|--------|----------|
| Google Drive | API интеграция |
| Notion | Export → import |
| Code files | С подсветкой синтаксиса |

## Citations (Цитирование)

Open WebUI автоматически отслеживает источники ответов.

### Формат цитат

```json
{
    "content": "Machine learning is a subset of AI...",
    "citations": [
        {
            "source": "ml_intro.pdf",
            "page": 5,
            "score": 0.92
        },
        {
            "source": "https://example.com/ml",
            "score": 0.87
        }
    ]
}
```

### Настройки

```bash
# Включить цитирование
ENABLE_RAG_CITATIONS=true

# Минимальный score для включения в цитаты
RAG_CITATION_THRESHOLD=0.7
```

## Troubleshooting

### Плохие результаты RAG

1. **Проверить embedding модель**
   - Использовать качественную модель (bge, e5)
   - Проверить соответствие языка

2. **Настроить chunking**
   - Уменьшить chunk size для точности
   - Увеличить overlap для контекста

3. **Включить hybrid search**
   - Комбинация semantic + keyword

4. **Добавить re-ranking**
   - CrossEncoder для улучшения top-K

### Низкая производительность

1. **Выбрать легкую embedding модель**
   ```bash
   RAG_EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
   ```

2. **Использовать GPU**
   ```bash
   # Docker с GPU
   docker run --gpus all ...
   ```

3. **External vector DB**
   - Qdrant, Milvus для больших объемов

### Проблемы с документами

1. **PDF не читается**
   - Проверить OCR настройки
   - Попробовать `unstructured` библиотеку

2. **Encoding ошибки**
   - Проверить кодировку файла
   - Использовать `chardet` для определения
