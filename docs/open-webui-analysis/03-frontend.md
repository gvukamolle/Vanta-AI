# Frontend - Svelte приложение

## Обзор

Frontend Open WebUI построен на **SvelteKit** — современном meta-framework для Svelte с SSR, routing и оптимизированной сборкой.

## Технологический стек

### Core
| Технология | Назначение |
|-----------|-----------|
| Svelte 4.x | Реактивный UI framework |
| SvelteKit | Meta-framework (routing, SSR) |
| TypeScript | Типизация |
| Vite | Build tool, HMR |

### Стилизация
| Технология | Назначение |
|-----------|-----------|
| Tailwind CSS | Utility-first CSS |
| @tailwindcss/typography | Prose стили |
| @tailwindcss/container-queries | Responsive containers |
| SASS | Препроцессор |

### UI Компоненты
| Библиотека | Назначение |
|-----------|-----------|
| bits-ui | Headless UI компоненты |
| paneforge | Resizable panels |
| svelte-confetti | Анимации |

### Редакторы
| Библиотека | Назначение |
|-----------|-----------|
| CodeMirror 6 | Code editor |
| TipTap | Rich text editor |
| ProseMirror | Document editing |

### Визуализация
| Библиотека | Назначение |
|-----------|-----------|
| Mermaid | Diagrams |
| Chart.js | Charts |
| Vega/Vega-Lite | Data viz |
| @xyflow/svelte | Flow diagrams |
| Leaflet | Maps |

### Утилиты
| Библиотека | Назначение |
|-----------|-----------|
| i18next | Internationalization |
| marked | Markdown parsing |
| KaTeX | Math rendering |
| highlight.js | Syntax highlighting |
| DOMPurify | XSS sanitization |
| dayjs | Date formatting |
| Fuse.js | Fuzzy search |
| socket.io-client | WebSocket |

## Структура src/

```
src/
├── app.html            # HTML template
├── app.css             # Global styles
├── app.d.ts            # TypeScript declarations
├── tailwind.css        # Tailwind config
│
├── routes/             # SvelteKit routes
│   ├── +layout.svelte  # Root layout
│   ├── +page.svelte    # Home page
│   ├── auth/           # Auth pages
│   ├── chat/           # Chat interface
│   ├── workspace/      # Admin workspace
│   └── ...
│
└── lib/                # Shared libraries
    ├── components/     # UI components
    ├── apis/           # API clients
    ├── stores/         # Svelte stores
    ├── utils/          # Helper functions
    ├── types/          # TypeScript types
    ├── i18n/           # Translations
    ├── workers/        # Web Workers
    └── pyodide/        # Python runtime
```

## Компоненты (lib/components/)

### Структура компонентов

```
components/
├── chat/               # Chat interface
│   ├── Chat.svelte
│   ├── Messages/
│   │   ├── Message.svelte
│   │   ├── UserMessage.svelte
│   │   └── AssistantMessage.svelte
│   ├── MessageInput/
│   │   ├── MessageInput.svelte
│   │   └── Attachments.svelte
│   └── Settings/
│
├── common/             # Shared components
│   ├── Modal.svelte
│   ├── Button.svelte
│   ├── Input.svelte
│   ├── Dropdown.svelte
│   └── Toast.svelte
│
├── layout/             # Layout components
│   ├── Sidebar.svelte
│   ├── Navbar.svelte
│   └── Footer.svelte
│
├── documents/          # Document handling
│   ├── FileUpload.svelte
│   ├── DocumentViewer.svelte
│   └── PDFViewer.svelte
│
├── admin/              # Admin panel
│   ├── Users/
│   ├── Models/
│   ├── Functions/
│   └── Settings/
│
└── icons/              # SVG icons
```

### Пример компонента

```svelte
<!-- lib/components/chat/Message.svelte -->
<script lang="ts">
    import { marked } from 'marked';
    import DOMPurify from 'dompurify';
    import { createEventDispatcher } from 'svelte';
    import type { Message } from '$lib/types';

    export let message: Message;
    export let isStreaming = false;

    const dispatch = createEventDispatcher();

    $: sanitizedContent = DOMPurify.sanitize(
        marked.parse(message.content)
    );

    function handleCopy() {
        navigator.clipboard.writeText(message.content);
        dispatch('copy', { messageId: message.id });
    }
</script>

<div class="message {message.role}">
    <div class="message-content prose dark:prose-invert">
        {@html sanitizedContent}
    </div>

    {#if !isStreaming}
        <div class="message-actions">
            <button on:click={handleCopy}>
                Copy
            </button>
        </div>
    {/if}
</div>

<style>
    .message {
        @apply p-4 rounded-lg;
    }
    .message.user {
        @apply bg-blue-100 dark:bg-blue-900;
    }
    .message.assistant {
        @apply bg-gray-100 dark:bg-gray-800;
    }
</style>
```

## State Management (lib/stores/)

### Основные stores

```typescript
// stores/index.ts
import { writable, derived } from 'svelte/store';

// User store
export const user = writable<User | null>(null);

// Chat store
export const chats = writable<Chat[]>([]);
export const currentChat = writable<Chat | null>(null);

// Models store
export const models = writable<Model[]>([]);
export const selectedModel = writable<string>('');

// Settings store
export const settings = writable<Settings>({
    theme: 'system',
    language: 'en',
    fontSize: 14,
});

// Derived stores
export const isAuthenticated = derived(user, $user => !!$user);
export const isAdmin = derived(user, $user => $user?.role === 'admin');
```

### Пример использования

```svelte
<script>
    import { user, isAdmin } from '$lib/stores';
    import { onMount } from 'svelte';

    onMount(() => {
        // Subscribe to store
        const unsubscribe = user.subscribe(value => {
            console.log('User changed:', value);
        });

        return unsubscribe;
    });
</script>

{#if $isAdmin}
    <AdminPanel />
{/if}

<p>Welcome, {$user?.name}</p>
```

## API Clients (lib/apis/)

### Структура

```
apis/
├── index.ts            # API exports
├── auth.ts             # Authentication
├── chats.ts            # Chat operations
├── models.ts           # Model management
├── files.ts            # File operations
├── ollama.ts           # Ollama integration
├── openai.ts           # OpenAI integration
└── utils.ts            # HTTP utilities
```

### Пример API client

```typescript
// apis/chats.ts
import { getApiBase, handleResponse } from './utils';

export async function getChats(token: string): Promise<Chat[]> {
    const response = await fetch(`${getApiBase()}/chats`, {
        headers: {
            'Authorization': `Bearer ${token}`,
            'Content-Type': 'application/json'
        }
    });
    return handleResponse(response);
}

export async function createChat(
    token: string,
    data: CreateChatRequest
): Promise<Chat> {
    const response = await fetch(`${getApiBase()}/chats/new`, {
        method: 'POST',
        headers: {
            'Authorization': `Bearer ${token}`,
            'Content-Type': 'application/json'
        },
        body: JSON.stringify(data)
    });
    return handleResponse(response);
}

export async function sendMessage(
    token: string,
    chatId: string,
    message: string,
    onChunk?: (chunk: string) => void
): Promise<void> {
    const response = await fetch(`${getApiBase()}/ollama/api/chat`, {
        method: 'POST',
        headers: {
            'Authorization': `Bearer ${token}`,
            'Content-Type': 'application/json'
        },
        body: JSON.stringify({
            model: 'llama2',
            messages: [{ role: 'user', content: message }],
            stream: true
        })
    });

    // Handle streaming response
    const reader = response.body?.getReader();
    const decoder = new TextDecoder();

    while (true) {
        const { done, value } = await reader!.read();
        if (done) break;

        const chunk = decoder.decode(value);
        const lines = chunk.split('\n').filter(Boolean);

        for (const line of lines) {
            const data = JSON.parse(line);
            if (data.message?.content) {
                onChunk?.(data.message.content);
            }
        }
    }
}
```

## i18n (Интернационализация)

### Конфигурация

```typescript
// lib/i18n/index.ts
import i18next from 'i18next';
import LanguageDetector from 'i18next-browser-languagedetector';

export const supportedLanguages = [
    'en', 'ru', 'zh', 'ja', 'ko', 'de', 'fr', 'es', 'pt', 'it',
    // ... 50+ языков
];

i18next
    .use(LanguageDetector)
    .init({
        fallbackLng: 'en',
        supportedLngs: supportedLanguages,
        interpolation: {
            escapeValue: false
        }
    });

export default i18next;
```

### Использование

```svelte
<script>
    import { t } from '$lib/i18n';
</script>

<h1>{$t('welcome.title')}</h1>
<p>{$t('welcome.description', { name: user.name })}</p>
```

### Структура переводов

```
i18n/
└── locales/
    ├── en/
    │   └── translation.json
    ├── ru/
    │   └── translation.json
    └── ...
```

## Routing (routes/)

### Структура роутов

```
routes/
├── +layout.svelte      # Root layout
├── +layout.ts          # Layout load function
├── +page.svelte        # Home (/)
├── +error.svelte       # Error page
│
├── auth/
│   ├── +page.svelte    # /auth (login/register)
│   └── callback/
│       └── +page.svelte # /auth/callback (OAuth)
│
├── chat/
│   ├── +page.svelte    # /chat (chat list)
│   └── [id]/
│       └── +page.svelte # /chat/:id (specific chat)
│
├── workspace/
│   ├── +layout.svelte  # Admin layout
│   ├── models/
│   │   └── +page.svelte # /workspace/models
│   ├── functions/
│   │   └── +page.svelte # /workspace/functions
│   └── users/
│       └── +page.svelte # /workspace/users
│
└── api/                # API routes (optional)
```

### Layout пример

```svelte
<!-- routes/+layout.svelte -->
<script lang="ts">
    import { user, settings } from '$lib/stores';
    import Sidebar from '$lib/components/layout/Sidebar.svelte';
    import Navbar from '$lib/components/layout/Navbar.svelte';

    export let data;

    $: theme = $settings.theme;
</script>

<div class="app" class:dark={theme === 'dark'}>
    {#if $user}
        <Sidebar />
    {/if}

    <main class="flex-1">
        <Navbar />
        <slot />
    </main>
</div>

<style>
    .app {
        @apply flex min-h-screen bg-white dark:bg-gray-900;
    }
</style>
```

## WebSocket интеграция

```typescript
// lib/socket.ts
import { io, Socket } from 'socket.io-client';
import { user } from '$lib/stores';
import { get } from 'svelte/store';

let socket: Socket | null = null;

export function initSocket(token: string) {
    socket = io(getSocketUrl(), {
        auth: { token },
        transports: ['websocket']
    });

    socket.on('connect', () => {
        console.log('Socket connected');
    });

    socket.on('chat_response', (data) => {
        // Handle streaming response
        handleChatResponse(data);
    });

    socket.on('notification', (data) => {
        // Handle notifications
        showNotification(data);
    });

    return socket;
}

export function sendMessage(chatId: string, content: string) {
    socket?.emit('chat_message', {
        chat_id: chatId,
        content
    });
}

export function disconnect() {
    socket?.disconnect();
    socket = null;
}
```

## Web Workers

### Pyodide Worker (Python в браузере)

```typescript
// lib/workers/pyodide.worker.ts
import { loadPyodide } from 'pyodide';

let pyodide: any = null;

self.onmessage = async (event) => {
    const { type, code } = event.data;

    if (type === 'init') {
        pyodide = await loadPyodide();
        self.postMessage({ type: 'ready' });
    }

    if (type === 'execute') {
        try {
            const result = await pyodide.runPythonAsync(code);
            self.postMessage({ type: 'result', result });
        } catch (error) {
            self.postMessage({ type: 'error', error: error.message });
        }
    }
};
```

## PWA Support

### manifest.json

```json
{
    "name": "Open WebUI",
    "short_name": "OpenWebUI",
    "start_url": "/",
    "display": "standalone",
    "background_color": "#ffffff",
    "theme_color": "#000000",
    "icons": [
        {
            "src": "/favicon.png",
            "sizes": "192x192",
            "type": "image/png"
        }
    ]
}
```

### Service Worker

```typescript
// service-worker.ts
import { build, files } from '$service-worker';

const CACHE_NAME = 'open-webui-v1';
const ASSETS = [...build, ...files];

self.addEventListener('install', (event) => {
    event.waitUntil(
        caches.open(CACHE_NAME).then((cache) => {
            return cache.addAll(ASSETS);
        })
    );
});

self.addEventListener('fetch', (event) => {
    event.respondWith(
        caches.match(event.request).then((cached) => {
            return cached || fetch(event.request);
        })
    );
});
```

## Сборка и оптимизация

### Vite Config

```typescript
// vite.config.ts
import { sveltekit } from '@sveltejs/kit/vite';
import { defineConfig } from 'vite';

export default defineConfig({
    plugins: [sveltekit()],
    build: {
        target: 'esnext',
        minify: 'esbuild',
        rollupOptions: {
            output: {
                manualChunks: {
                    'vendor-svelte': ['svelte'],
                    'vendor-codemirror': ['codemirror', '@codemirror/lang-javascript'],
                    'vendor-chart': ['chart.js', 'mermaid']
                }
            }
        }
    },
    optimizeDeps: {
        include: ['marked', 'highlight.js', 'katex']
    }
});
```

### NPM Scripts

```json
{
    "scripts": {
        "dev": "vite dev",
        "dev:5050": "vite dev --port 5050",
        "build": "vite build",
        "build:watch": "vite build --watch",
        "preview": "vite preview",
        "check": "svelte-kit sync && svelte-check --tsconfig ./tsconfig.json",
        "check:watch": "svelte-kit sync && svelte-check --tsconfig ./tsconfig.json --watch",
        "lint": "eslint .",
        "format": "prettier --write .",
        "test:frontend": "vitest",
        "cy:open": "cypress open"
    }
}
```

## Тестирование

### Vitest (Unit)

```typescript
// tests/components/Button.test.ts
import { render, fireEvent } from '@testing-library/svelte';
import Button from '$lib/components/common/Button.svelte';

describe('Button', () => {
    it('renders with text', () => {
        const { getByText } = render(Button, { props: { text: 'Click me' } });
        expect(getByText('Click me')).toBeInTheDocument();
    });

    it('handles click', async () => {
        const onClick = vi.fn();
        const { getByRole } = render(Button, {
            props: { text: 'Click', onClick }
        });

        await fireEvent.click(getByRole('button'));
        expect(onClick).toHaveBeenCalled();
    });
});
```

### Cypress (E2E)

```typescript
// cypress/e2e/chat.cy.ts
describe('Chat', () => {
    beforeEach(() => {
        cy.login('test@example.com', 'password');
    });

    it('sends a message', () => {
        cy.visit('/chat');
        cy.get('[data-cy="message-input"]').type('Hello!');
        cy.get('[data-cy="send-button"]').click();
        cy.get('[data-cy="message"]').should('contain', 'Hello!');
    });
});
```
