# Архитектура системы

## Технический стек
- **Frontend**: React + TypeScript
- **Backend**: Java микросервисы (Spring Boot)
- **Базы данных**: PostgreSQL
- **Infrastructure**: OpenShift + Jenkins

## Микросервисы
1. **user-service** - управление пользователями
2. **booking-service** - бронирования
3. **search-service** - поиск гостиниц
4. **notification-service** - уведомления

## Схема
```mermaid
graph TB
    A[Frontend] --> B[API Gateway]
    B --> C[Booking Service]
    B --> D[User Service]
    C --> E[(Booking DB)]
    D --> F[(User DB)]