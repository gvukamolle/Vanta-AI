# Аутентификация и авторизация

## Обзор

Open WebUI поддерживает множество методов аутентификации:
- Локальная аутентификация (email/password)
- OAuth 2.0 / OpenID Connect (SSO)
- LDAP / Active Directory
- Trusted Header (reverse proxy)
- API Keys

## Role-Based Access Control (RBAC)

### Роли пользователей

| Роль | Описание | Права |
|------|----------|-------|
| `pending` | Ожидает подтверждения | Нет доступа |
| `user` | Обычный пользователь | Чаты, документы, собственные данные |
| `admin` | Администратор | Полный доступ, управление системой |

### Иерархия доступа

```
admin
  └── Полный доступ к системе
      ├── Управление пользователями
      ├── Настройка моделей
      ├── Functions и Tools
      ├── Системные настройки
      └── Просмотр чатов других пользователей*

user
  └── Ограниченный доступ
      ├── Собственные чаты
      ├── Загрузка документов
      ├── Использование моделей**
      └── Создание промптов

pending
  └── Нет доступа (ожидание)

* При ENABLE_ADMIN_CHAT_ACCESS=True
** Согласно настройкам модели
```

## Локальная аутентификация

### Регистрация

```python
# POST /auths/signup
{
    "email": "user@example.com",
    "password": "SecurePassword123!",
    "name": "John Doe"
}
```

### Логин

```python
# POST /auths/signin
{
    "email": "user@example.com",
    "password": "SecurePassword123!"
}

# Response
{
    "token": "eyJhbGciOiJIUzI1NiIs...",
    "token_type": "bearer",
    "expires_in": 2419200,  # 4 weeks
    "user": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "email": "user@example.com",
        "name": "John Doe",
        "role": "user",
        "profile_image_url": "/user.png"
    }
}
```

### Переменные окружения

| Переменная | Описание | Default |
|-----------|----------|---------|
| `WEBUI_AUTH` | Включить аутентификацию | `True` |
| `ENABLE_SIGNUP` | Разрешить регистрацию | `True` |
| `ENABLE_PASSWORD_AUTH` | Разрешить логин по паролю | `True` |
| `DEFAULT_USER_ROLE` | Роль новых пользователей | `pending` |
| `WEBUI_SECRET_KEY` | JWT secret key | auto-generated |
| `JWT_EXPIRES_IN` | Время жизни токена | `4w` |

### Валидация пароля

```bash
# Включить валидацию
ENABLE_PASSWORD_VALIDATION=True

# Regex паттерн (пример: минимум 8 символов, буквы и цифры)
PASSWORD_VALIDATION_REGEX_PATTERN=^(?=.*[A-Za-z])(?=.*\d)[A-Za-z\d]{8,}$
```

## OAuth 2.0 / OpenID Connect

### Поддерживаемые провайдеры

| Провайдер | Переменные |
|-----------|-----------|
| Google | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` |
| Microsoft | `MICROSOFT_CLIENT_ID`, `MICROSOFT_CLIENT_SECRET`, `MICROSOFT_CLIENT_TENANT_ID` |
| GitHub | `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` |
| Generic OIDC | `OAUTH_CLIENT_ID`, `OAUTH_CLIENT_SECRET`, `OPENID_PROVIDER_URL` |

### Конфигурация Google

```bash
GOOGLE_CLIENT_ID=your-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-client-secret
GOOGLE_OAUTH_SCOPE=openid email profile
OPENID_PROVIDER_URL=https://accounts.google.com/.well-known/openid-configuration
```

### Конфигурация Microsoft (Azure AD)

```bash
MICROSOFT_CLIENT_ID=your-application-id
MICROSOFT_CLIENT_SECRET=your-client-secret
MICROSOFT_CLIENT_TENANT_ID=your-tenant-id

# Или через generic OIDC
OAUTH_CLIENT_ID=your-application-id
OAUTH_CLIENT_SECRET=your-client-secret
OPENID_PROVIDER_URL=https://login.microsoftonline.com/{tenant-id}/v2.0/.well-known/openid-configuration
```

### Конфигурация Generic OIDC

```bash
# Обязательные
OAUTH_CLIENT_ID=your-client-id
OAUTH_CLIENT_SECRET=your-client-secret
OPENID_PROVIDER_URL=https://auth.example.com/.well-known/openid-configuration

# Опциональные
OAUTH_PROVIDER_NAME=My SSO          # Название на кнопке
OAUTH_SCOPES=openid email profile   # OAuth scopes
OPENID_REDIRECT_URI=https://webui.example.com/oauth/oidc/callback

# URL приложения (обязательно для OAuth)
WEBUI_URL=https://webui.example.com
```

### OAuth Flow

```
┌────────────┐     ┌─────────────┐     ┌──────────────┐
│   User     │────▶│  Open WebUI │────▶│ OAuth Server │
│  Browser   │     │  /auth      │     │  (Google,    │
└────────────┘     └─────────────┘     │   Azure...)  │
      │                                 └──────────────┘
      │                                        │
      │◀───────── Redirect to provider ────────│
      │                                        │
      │────────── User authenticates ─────────▶│
      │                                        │
      │◀───────── Redirect with code ──────────│
      │                                        │
      ▼                                        │
┌────────────┐     ┌─────────────┐             │
│   User     │◀────│  Open WebUI │◀────────────┘
│  Browser   │     │  /callback  │  Exchange code
└────────────┘     └─────────────┘  for tokens
                          │
                          ▼
                   ┌─────────────┐
                   │  Create JWT │
                   │  + Session  │
                   └─────────────┘
```

### OAuth Group Management

```bash
# Синхронизировать группы из OAuth провайдера
ENABLE_OAUTH_GROUP_MANAGEMENT=true

# Claim с группами в токене
OAUTH_GROUP_CLAIM=groups

# Ограничить доступ по ролям
OAUTH_ALLOWED_ROLES=users,developers

# Назначить admin по ролям
OAUTH_ADMIN_ROLES=admins,superusers
```

## LDAP / Active Directory

### Базовая конфигурация

```bash
# Включить LDAP
ENABLE_LDAP=true

# Сервер
LDAP_SERVER_HOST=ldap.example.com
LDAP_SERVER_PORT=636        # 389 для LDAP, 636 для LDAPS
LDAP_USE_TLS=true

# Bind credentials
LDAP_APP_DN=cn=service,dc=example,dc=com
LDAP_APP_PASSWORD=service-password

# Search parameters
LDAP_SEARCH_BASE=ou=users,dc=example,dc=com
LDAP_SEARCH_FILTER=(&(objectClass=person)(sAMAccountName={input}))

# Attribute mapping
LDAP_ATTRIBUTE_FOR_USERNAME=sAMAccountName
LDAP_ATTRIBUTE_FOR_MAIL=mail
```

### Azure AD Domain Services

```bash
ENABLE_LDAP=true
LDAP_SERVER_HOST=ldaps://aadds.contoso.com
LDAP_SERVER_PORT=636
LDAP_USE_TLS=true
LDAP_CIPHERS=DEFAULT

LDAP_APP_DN=CN=Service Account,OU=Users,DC=contoso,DC=onmicrosoft,DC=com
LDAP_APP_PASSWORD=your-password

LDAP_SEARCH_BASE=DC=contoso,DC=onmicrosoft,DC=com
LDAP_SEARCH_FILTER=(&(objectClass=user)(sAMAccountName={input}))

LDAP_ATTRIBUTE_FOR_USERNAME=sAMAccountName
LDAP_ATTRIBUTE_FOR_MAIL=mail
```

### LDAP Group Management

```bash
# Синхронизация групп
ENABLE_LDAP_GROUP_MANAGEMENT=true
LDAP_GROUP_SEARCH_BASE=ou=groups,dc=example,dc=com
LDAP_GROUP_SEARCH_FILTER=(member={user_dn})
LDAP_GROUP_NAME_ATTRIBUTE=cn
```

## Trusted Header Authentication

Для интеграции с reverse proxy (Nginx, Traefik, Authentik, oauth2-proxy).

### Конфигурация

```bash
# Email header
WEBUI_AUTH_TRUSTED_EMAIL_HEADER=X-Auth-Email

# Опционально: имя и аватар
WEBUI_AUTH_TRUSTED_NAME_HEADER=X-Auth-Name
WEBUI_AUTH_TRUSTED_PICTURE_HEADER=X-Auth-Picture
```

### Nginx пример

```nginx
server {
    listen 443 ssl;
    server_name webui.example.com;

    location / {
        # Аутентификация через sub-request
        auth_request /auth;

        # Передача заголовков
        auth_request_set $auth_email $upstream_http_x_auth_email;
        proxy_set_header X-Auth-Email $auth_email;

        proxy_pass http://open-webui:8080;
    }

    location = /auth {
        internal;
        proxy_pass http://auth-server/verify;
    }
}
```

### Authentik пример

```yaml
# docker-compose.yml
services:
  authentik-proxy:
    image: ghcr.io/goauthentik/proxy
    environment:
      AUTHENTIK_HOST: https://auth.example.com
      AUTHENTIK_INSECURE: "false"
      AUTHENTIK_TOKEN: your-outpost-token

  open-webui:
    environment:
      WEBUI_AUTH_TRUSTED_EMAIL_HEADER: X-authentik-email
      WEBUI_AUTH_TRUSTED_NAME_HEADER: X-authentik-name
```

## API Keys

### Включение

```bash
ENABLE_API_KEYS=true
```

### Создание ключа

```python
# POST /auths/api_key
# Header: Authorization: Bearer {user_jwt_token}

# Response
{
    "api_key": "sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

### Использование

```bash
curl -X POST https://webui.example.com/api/v1/chat/completions \
  -H "Authorization: Bearer sk-xxxxxxxxxxxxxxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama2",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

### Ограничение endpoints

```bash
# Разрешить только определенные endpoints
ENABLE_API_KEYS_ENDPOINT_RESTRICTIONS=true
API_KEYS_ALLOWED_ENDPOINTS=/api/v1/chat/completions,/api/v1/models
```

## Управление сессиями

### JWT конфигурация

```bash
# Secret key (обязательно в production!)
WEBUI_SECRET_KEY=your-very-secure-secret-key-min-32-chars

# Время жизни токена
JWT_EXPIRES_IN=4w  # 4 weeks

# Форматы: s (секунды), m (минуты), h (часы), d (дни), w (недели)
```

### Redis Sessions

Для multi-worker deployments:

```bash
REDIS_URL=redis://redis:6379/0
REDIS_KEY_PREFIX=open-webui

# Сессии автоматически используют Redis при наличии REDIS_URL
```

### Cookie настройки

```bash
# SameSite policy
WEBUI_SESSION_COOKIE_SAME_SITE=lax  # strict, lax, none

# Secure flag (только HTTPS)
WEBUI_SESSION_COOKIE_SECURE=true
```

## Безопасность

### Рекомендации для production

1. **Установить WEBUI_SECRET_KEY**
   ```bash
   # Генерация secure key
   python -c "import secrets; print(secrets.token_hex(32))"
   ```

2. **Использовать HTTPS**
   - Настроить SSL через reverse proxy
   - Установить `WEBUI_SESSION_COOKIE_SECURE=true`

3. **Ограничить регистрацию**
   ```bash
   ENABLE_SIGNUP=false
   # Или использовать pending role
   DEFAULT_USER_ROLE=pending
   ```

4. **Настроить CORS**
   ```bash
   CORS_ALLOW_ORIGIN=https://your-domain.com
   ```

5. **Включить audit logs**
   ```bash
   ENABLE_AUDIT_LOGS_FILE=true
   AUDIT_LOG_LEVEL=REQUEST  # или REQUEST_RESPONSE
   ```

### Защита от атак

| Угроза | Защита |
|--------|--------|
| Brute force | Rate limiting (встроено) |
| Session hijacking | Secure cookies, HTTPS |
| XSS | DOMPurify, CSP headers |
| CSRF | SameSite cookies |
| Injection | Pydantic validation |

## Примеры интеграций

### Keycloak

```bash
OAUTH_CLIENT_ID=open-webui
OAUTH_CLIENT_SECRET=your-client-secret
OPENID_PROVIDER_URL=https://keycloak.example.com/realms/master/.well-known/openid-configuration
OAUTH_PROVIDER_NAME=Keycloak SSO
WEBUI_URL=https://webui.example.com
```

### Authelia

```bash
OAUTH_CLIENT_ID=open-webui
OAUTH_CLIENT_SECRET=your-client-secret
OPENID_PROVIDER_URL=https://auth.example.com/.well-known/openid-configuration
OAUTH_SCOPES=openid profile email groups
```

### Cloudflare Access

```bash
WEBUI_AUTH_TRUSTED_EMAIL_HEADER=Cf-Access-Authenticated-User-Email
```
