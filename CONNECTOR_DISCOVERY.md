# Portainer Connector — Discovery & Vendor API Specification

**Официальный сайт:** https://www.portainer.io  
**Базовый эндпоинт API:** `https://<portainer-server>/api`  
**Схема авторизации:** Portainer API Key (X-API-Key header)

## Поддерживаемые сущности API
- окружения эндпоинты (/api/endpoints)
- стеки (/api/stacks)
- контейнеры
- шаблоны приложений

## Архитектурные требования
- Использование безопасного клиента с контролем таймаутов, повторных попыток (backoff) и обработкой rate limit.
- Валидация входных данных через Pydantic-схемы без утечки чувствительных полей в логи.
- Тестовая точка проверки подключения: `GET /api/endpoints`.
