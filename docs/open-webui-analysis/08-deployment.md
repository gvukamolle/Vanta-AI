# Развертывание Open WebUI

## Методы установки

| Метод | Сложность | Рекомендуется для |
|-------|-----------|-------------------|
| Docker | Низкая | Большинство случаев |
| Docker Compose | Низкая | Production с доп. сервисами |
| pip install | Средняя | Разработка, интеграция |
| Kubernetes | Высокая | Enterprise, масштабирование |

## Docker

### Базовая установка

```bash
docker run -d \
  -p 3000:8080 \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```

### С Ollama (bundled)

```bash
docker run -d \
  -p 3000:8080 \
  --gpus all \
  -v ollama:/root/.ollama \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:ollama
```

### С внешним Ollama

```bash
# Ollama на host машине
docker run -d \
  -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -e OLLAMA_BASE_URL=http://host.docker.internal:11434 \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main

# Ollama в другом контейнере
docker run -d \
  -p 3000:8080 \
  --network=ollama-net \
  -e OLLAMA_BASE_URL=http://ollama:11434 \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```

### Slim образ (меньше размер)

```bash
docker run -d \
  -p 3000:8080 \
  -v open-webui:/app/backend/data \
  --name open-webui \
  ghcr.io/open-webui/open-webui:slim
```

## Docker Compose

### Базовый stack

```yaml
# docker-compose.yaml
version: '3.8'

services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    ports:
      - "3000:8080"
    volumes:
      - open-webui-data:/app/backend/data
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
    depends_on:
      - ollama
    restart: always

  ollama:
    image: ollama/ollama:latest
    container_name: ollama
    volumes:
      - ollama-data:/root/.ollama
    ports:
      - "11434:11434"
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    restart: always

volumes:
  open-webui-data:
  ollama-data:
```

### Production stack с PostgreSQL и Redis

```yaml
# docker-compose.prod.yaml
version: '3.8'

services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    ports:
      - "8080:8080"
    volumes:
      - ./data:/app/backend/data
    environment:
      - ENV=prod
      - WEBUI_SECRET_KEY=${WEBUI_SECRET_KEY}
      - DATABASE_URL=postgresql://openwebui:${DB_PASSWORD}@postgres:5432/openwebui
      - REDIS_URL=redis://redis:6379/0
      - OLLAMA_BASE_URL=http://ollama:11434
      - VECTOR_DB=pgvector
      - PGVECTOR_DB_URL=postgresql://openwebui:${DB_PASSWORD}@postgres:5432/openwebui
      - UVICORN_WORKERS=4
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_started
    restart: always

  postgres:
    image: pgvector/pgvector:pg16
    container_name: postgres
    environment:
      - POSTGRES_USER=openwebui
      - POSTGRES_PASSWORD=${DB_PASSWORD}
      - POSTGRES_DB=openwebui
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U openwebui"]
      interval: 5s
      timeout: 5s
      retries: 5
    restart: always

  redis:
    image: redis:7-alpine
    container_name: redis
    volumes:
      - redis-data:/data
    restart: always

  ollama:
    image: ollama/ollama:latest
    container_name: ollama
    volumes:
      - ollama-data:/root/.ollama
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    restart: always

  nginx:
    image: nginx:alpine
    container_name: nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    depends_on:
      - open-webui
    restart: always

volumes:
  postgres-data:
  redis-data:
  ollama-data:
```

### Nginx конфигурация

```nginx
# nginx.conf
events {
    worker_connections 1024;
}

http {
    upstream openwebui {
        server open-webui:8080;
    }

    server {
        listen 80;
        server_name ai.example.com;
        return 301 https://$server_name$request_uri;
    }

    server {
        listen 443 ssl http2;
        server_name ai.example.com;

        ssl_certificate /etc/nginx/ssl/fullchain.pem;
        ssl_certificate_key /etc/nginx/ssl/privkey.pem;

        # Security headers
        add_header X-Frame-Options DENY;
        add_header X-Content-Type-Options nosniff;
        add_header X-XSS-Protection "1; mode=block";

        # Timeouts for long requests
        proxy_read_timeout 300;
        proxy_connect_timeout 300;
        proxy_send_timeout 300;

        location / {
            proxy_pass http://openwebui;
            proxy_http_version 1.1;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;

            # WebSocket support
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
        }
    }
}
```

## Python pip

### Установка

```bash
# Создать виртуальное окружение
python -m venv venv
source venv/bin/activate

# Установить
pip install open-webui

# Запустить
open-webui serve

# Или с параметрами
DATA_DIR=./data open-webui serve --port 8080 --host 0.0.0.0
```

### Разработка

```bash
# Клонировать репозиторий
git clone https://github.com/open-webui/open-webui.git
cd open-webui

# Backend
cd backend
pip install -r requirements.txt
./dev.sh

# Frontend (в другом терминале)
cd ..
npm install
npm run dev
```

## Kubernetes

### Helm Chart

```bash
# Добавить репозиторий
helm repo add open-webui https://helm.openwebui.com
helm repo update

# Установить
helm install open-webui open-webui/open-webui \
  --namespace open-webui \
  --create-namespace \
  --set persistence.enabled=true \
  --set persistence.size=10Gi
```

### Values.yaml

```yaml
# values.yaml
replicaCount: 2

image:
  repository: ghcr.io/open-webui/open-webui
  tag: main

persistence:
  enabled: true
  size: 10Gi
  storageClass: standard

ingress:
  enabled: true
  className: nginx
  hosts:
    - host: ai.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: ai-tls
      hosts:
        - ai.example.com

env:
  WEBUI_SECRET_KEY:
    valueFrom:
      secretKeyRef:
        name: open-webui-secrets
        key: secret-key
  DATABASE_URL:
    valueFrom:
      secretKeyRef:
        name: open-webui-secrets
        key: database-url
  REDIS_URL:
    valueFrom:
      secretKeyRef:
        name: open-webui-secrets
        key: redis-url

resources:
  requests:
    cpu: 500m
    memory: 1Gi
  limits:
    cpu: 2000m
    memory: 4Gi

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 80
```

### Kustomize

```yaml
# kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: open-webui

resources:
  - deployment.yaml
  - service.yaml
  - ingress.yaml
  - pvc.yaml

configMapGenerator:
  - name: open-webui-config
    literals:
      - OLLAMA_BASE_URL=http://ollama:11434
      - ENABLE_SIGNUP=false

secretGenerator:
  - name: open-webui-secrets
    literals:
      - WEBUI_SECRET_KEY=your-secret-key
      - DATABASE_URL=postgresql://user:pass@postgres:5432/openwebui
```

## GPU Support

### NVIDIA Docker

```bash
# Установить nvidia-container-toolkit
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | \
  sudo tee /etc/apt/sources.list.d/nvidia-docker.list

sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
sudo systemctl restart docker

# Запустить с GPU
docker run --gpus all ...
```

### Docker Compose GPU

```yaml
services:
  ollama:
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
```

## Мониторинг и Health Checks

### Health Endpoint

```bash
curl http://localhost:8080/health
# {"status": "ok"}
```

### Docker Healthcheck

```yaml
services:
  open-webui:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

### Prometheus Metrics

```bash
# OpenTelemetry интеграция
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317
```

## Backup и Restore

### Backup

```bash
# SQLite
cp ./data/webui.db ./backup/webui-$(date +%Y%m%d).db

# PostgreSQL
docker exec postgres pg_dump -U openwebui openwebui > backup.sql

# Volumes
docker run --rm -v open-webui:/data -v $(pwd):/backup \
  alpine tar czf /backup/open-webui-backup.tar.gz /data
```

### Restore

```bash
# SQLite
cp ./backup/webui-YYYYMMDD.db ./data/webui.db

# PostgreSQL
docker exec -i postgres psql -U openwebui openwebui < backup.sql

# Volumes
docker run --rm -v open-webui:/data -v $(pwd):/backup \
  alpine tar xzf /backup/open-webui-backup.tar.gz -C /
```

## Обновление

### Docker

```bash
# Остановить контейнер
docker stop open-webui

# Удалить старый образ
docker rm open-webui

# Скачать новый
docker pull ghcr.io/open-webui/open-webui:main

# Запустить
docker run -d ... (как при установке)
```

### Docker Compose

```bash
docker compose pull
docker compose up -d
```

### Миграции БД

При обновлении миграции выполняются автоматически. При `UVICORN_WORKERS > 1`:

```bash
# Сначала запустить с одним worker для миграции
UVICORN_WORKERS=1 docker compose up -d

# Дождаться завершения миграции
docker compose logs -f open-webui | grep -i migration

# Затем увеличить workers
UVICORN_WORKERS=4 docker compose up -d
```

## Troubleshooting

### Логи

```bash
# Docker
docker logs open-webui -f

# Конкретные логи
docker logs open-webui 2>&1 | grep ERROR
```

### Частые проблемы

**1. Connection refused to Ollama**
```bash
# Проверить сеть
docker network ls
docker network inspect bridge

# Использовать host network или правильный hostname
--add-host=host.docker.internal:host-gateway
```

**2. Permission denied на volumes**
```bash
# Проверить права
ls -la ./data

# Изменить владельца
chown -R 1000:1000 ./data
```

**3. Out of memory**
```bash
# Увеличить лимиты
docker run --memory=4g ...
```

**4. Медленный старт**
```bash
# Проверить загрузку моделей
docker logs ollama

# Pre-pull модели
docker exec ollama ollama pull llama2
```

## Security Checklist

- [ ] Установить `WEBUI_SECRET_KEY`
- [ ] Настроить HTTPS через reverse proxy
- [ ] Ограничить `CORS_ALLOW_ORIGIN`
- [ ] Отключить `ENABLE_SIGNUP` в production
- [ ] Использовать strong passwords
- [ ] Настроить firewall
- [ ] Включить audit logs
- [ ] Регулярные backups
- [ ] Обновлять образы
