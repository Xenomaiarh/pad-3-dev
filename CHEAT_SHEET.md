# 🎯 CHEAT SHEET - Микросервисная архитектура + Docker + GitHub Actions

## 📋 СОДЕРЖАНИЕ
1. [Архитектура проекта](#архитектура-проекта)
2. [Микросервисы](#микросервисы)
3. [Docker & Docker Compose](#docker--docker-compose)
4. [GitHub Actions CI/CD](#github-actions-cicd)
5. [Трудности и решения](#трудности-и-решения)
6. [Возможные вопросы на защите](#возможные-вопросы-на-защите)
7. [Команды для демонстрации](#команды-для-демонстрации)

---

## 🏗️ АРХИТЕКТУРА ПРОЕКТА

### Общая структура
```
eapp_micro/
├── app/                          # Next.js frontend (клиентская часть)
├── services/                     # Микросервисы (12 сервисов)
│   ├── auth-service/            # Аутентификация и авторизация
│   ├── user-service/            # Управление профилями пользователей
│   ├── catalog-service/         # Управление каталогом товаров
│   ├── inventory-service/       # Управление складом
│   ├── order-service/           # Управление заказами
│   ├── payment-service/         # Обработка платежей
│   ├── shipping-service/        # Доставка и логистика
│   ├── merchant-service/        # Управление продавцами
│   ├── review-service/          # Отзывы и рейтинги
│   ├── wishlist-service/        # Список желаний
│   ├── notification-service/    # Система уведомлений
│   └── analytics-service/       # Аналитика и статистика
├── gateway/                      # API Gateway (Express)
├── docker-compose.yml           # Оркестрация контейнеров
└── .github/workflows/           # CI/CD пайплайны
```

### Архитектурный паттерн: **Microservices + API Gateway**

**Почему этот паттерн?**
- **Независимое развертывание**: каждый сервис можно обновлять отдельно
- **Технологическая гибкость**: разные сервисы могут использовать разные технологии
- **Масштабируемость**: можно масштабировать только нужные сервисы
- **Отказоустойчивость**: падение одного сервиса не роняет всю систему

---

## 🔧 МИКРОСЕРВИСЫ

### 1. **Auth Service** (порт 3001)
**Назначение**: Централизованная аутентификация и управление пользователями

**Основные функции**:
- Регистрация пользователей (POST /api/auth/register)
- Логин с JWT токенами (POST /api/auth/login)
- Проверка токенов (GET /api/auth/verify)
- Управление сессиями

**База данных**: MySQL (`eapp_auth`)

**Ключевые технологии**:
- JWT (jsonwebtoken) для токенов
- bcrypt для хеширования паролей
- Prisma ORM для работы с БД

**Важно**: Этот сервис генерирует JWT токены, которые другие сервисы проверяют через middleware

### 2. **Catalog Service** (порт 3002)
**Назначение**: Управление каталогом продуктов

**Основные функции**:
- CRUD операции с продуктами
- Категоризация товаров
- Поиск и фильтрация
- Управление атрибутами товаров (цвет, размер, изображения)

**База данных**: MySQL (`eapp_catalog`)

**Схема данных**:
```prisma
model Product {
  id          String   @id @default(uuid())
  name        String
  description String?
  price       Float
  category    String
  stock       Int
  images      String[] // JSON массив
  colors      String[] // JSON массив
  sizes       String[] // JSON массив
}
```

### 3. **Inventory Service** (порт 3003)
**Назначение**: Управление складскими запасами

**Основные функции**:
- Отслеживание остатков товаров
- Резервирование товаров при заказе
- Обновление количества после продажи
- Уведомления о низких запасах

**База данных**: MySQL (`eapp_inventory`)

**Интеграция**: Работает с catalog-service и order-service

### 4. **Order Service** (порт 3004)
**Назначение**: Управление заказами

**Основные функции**:
- Создание заказов
- Отслеживание статусов (pending, processing, shipped, delivered)
- История заказов пользователя
- Расчет общей стоимости

**База данных**: MySQL (`eapp_orders`)

**Схема Order**:
```prisma
model Order {
  id         String      @id @default(uuid())
  userId     String
  items      OrderItem[]
  totalPrice Float
  status     String      // pending, processing, shipped, delivered
  createdAt  DateTime    @default(now())
  updatedAt  DateTime    @updatedAt
}
```

**Важно**: Этот сервис взаимодействует с inventory-service для проверки наличия товаров

### 5. **Merchant Service** (порт 3005)
**Назначение**: Управление продавцами (мультивендор платформа)

**Основные функции**:
- Регистрация продавцов
- Управление магазинами
- Статистика продаж
- Комиссии и выплаты

**База данных**: MySQL (`eapp_merchants`)

### 6. **Notification Service** (порт 3006)
**Назначение**: Система уведомлений в реальном времени

**Основные функции**:
- WebSocket соединения для real-time уведомлений
- Отправка уведомлений о заказах
- Уведомления о низких запасах
- Системные оповещения

**Технологии**: Socket.IO для WebSocket

**Важно**: Единственный сервис с постоянным соединением к клиенту

### 7. **Analytics Service** (порт 3007)
**Назначение**: Сбор и анализ данных

**Основные функции**:
- Статистика продаж
- Популярные товары
- Аналитика пользователей
- Дашборды для администраторов

**База данных**: MySQL (`eapp_analytics`)

### 8. **User Service** (порт 3008)
**Назначение**: Управление профилями и данными пользователей

**Основные функции**:
- Управление профилями пользователей
- Обновление персональной информации
- Адреса доставки
- История активности
- Настройки аккаунта

**База данных**: MySQL (`eapp_users`)

**Интеграция**: Работает с auth-service (получает userId) и order-service

### 9. **Payment Service** (порт 3009)
**Назначение**: Обработка платежей и финансовых транзакций

**Основные функции**:
- Обработка платежей (карты, электронные кошельки)
- Интеграция с платежными шлюзами (Stripe, PayPal)
- История транзакций
- Возвраты и refunds
- Проверка безопасности платежей

**База данных**: MySQL (`eapp_payments`)

**Важно**: Критический сервис для безопасности - обработка чувствительных финансовых данных

### 10. **Shipping Service** (порт 3010)
**Назначение**: Управление доставкой и логистикой

**Основные функции**:
- Расчет стоимости доставки
- Интеграция с курьерскими службами
- Отслеживание посылок
- Управление статусами доставки
- Выбор способов доставки

**База данных**: MySQL (`eapp_shipping`)

**Интеграция**: Работает с order-service для обновления статусов доставки

### 11. **Review Service** (порт 3011)
**Назначение**: Система отзывов и рейтингов

**Основные функции**:
- Создание отзывов на товары
- Система рейтингов (1-5 звезд)
- Модерация отзывов
- Фото в отзывах
- Полезность отзывов (лайки/дизлайки)
- Фильтрация по рейтингу

**База данных**: MySQL (`eapp_reviews`)

**Схема Review**:
```prisma
model Review {
  id        String   @id @default(uuid())
  productId String
  userId    String
  rating    Int      // 1-5
  comment   String?
  images    String[] // Фото от пользователей
  helpful   Int      @default(0)
  createdAt DateTime @default(now())
}
```

### 12. **Wishlist Service** (порт 3012)
**Назначение**: Управление списками желаний пользователей

**Основные функции**:
- Добавление товаров в избранное
- Удаление из списка желаний
- Просмотр списка желаний
- Уведомления о снижении цен
- Уведомления о возвращении в наличие

**База данных**: MySQL (`eapp_wishlist`)

**Схема Wishlist**:
```prisma
model WishlistItem {
  id        String   @id @default(uuid())
  userId    String
  productId String
  addedAt   DateTime @default(now())
}
```

**Интеграция**: Работает с catalog-service для получения актуальной информации о товарах

### 13. **API Gateway** (порт 8000)
**Назначение**: Единая точка входа для всех запросов

**Функции**:
- Маршрутизация запросов к нужным микросервисам
- Аутентификация запросов (проверка JWT)
- Rate limiting
- Логирование всех запросов
- CORS обработка

**Маршрутизация**:
```javascript
/api/auth/*        -> auth-service:3001
/api/products/*    -> catalog-service:3002
/api/inventory/*   -> inventory-service:3003
/api/orders/*      -> order-service:3004
/api/merchants/*   -> merchant-service:3005
/api/notifications/* -> notification-service:3006
/api/analytics/*   -> analytics-service:3007
/api/users/*       -> user-service:3008
/api/payments/*    -> payment-service:3009
/api/shipping/*    -> shipping-service:3010
/api/reviews/*     -> review-service:3011
/api/wishlist/*    -> wishlist-service:3012
```

---

## 🐳 DOCKER & DOCKER COMPOSE

### Dockerfile (типовой для микросервиса)
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN apk add --no-cache openssl openssl-dev  # Для Prisma
RUN npm install --include=dev
COPY . .
RUN npx prisma generate || true
EXPOSE 3001
CMD ["sh", "-c", "npx prisma migrate deploy && npm start"]
```

**Ключевые моменты**:
- `node:18-alpine` - минимальный образ (меньше размер)
- Multi-stage build не используется (можно улучшить)
- Prisma migrate запускается при старте контейнера
- Порты пробрасываются в docker-compose.yml

### Docker Compose структура

**Сервисы в compose**:
```yaml
services:
  mysql:               # Общая БД для всех сервисов
  auth-service:        # Микросервис аутентификации
  catalog-service:     # Микросервис каталога
  inventory-service:   # Микросервис склада
  order-service:       # Микросервис заказов
  merchant-service:    # Микросервис продавцов
  notification-service: # Микросервис уведомлений
  analytics-service:   # Микросервис аналитики
  user-service:        # Микросервис профилей пользователей
  payment-service:     # Микросервис платежей
  shipping-service:    # Микросервис доставки
  review-service:      # Микросервис отзывов
  wishlist-service:    # Микросервис списков желаний
  gateway:             # API Gateway
  frontend:            # Next.js приложение
```

**Важные концепции Docker Compose**:

1. **Networks**:
```yaml
networks:
  eapp-network:
    driver: bridge
```
Все сервисы в одной сети, могут общаться по имени сервиса

2. **Volumes**:
```yaml
volumes:
  mysql_data:  # Персистентность данных БД
```

3. **Environment Variables**:
```yaml
environment:
  DATABASE_URL: "mysql://root:password@mysql:3306/eapp_auth"
  JWT_SECRET: "your-secret-key"
```

4. **Depends On**:
```yaml
depends_on:
  - mysql
```
Гарантирует порядок запуска (сначала БД, потом сервисы)

5. **Health Checks**:
```yaml
healthcheck:
  test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
  interval: 10s
  timeout: 5s
  retries: 5
```

### Docker команды для работы

**Сборка и запуск**:
```bash
# Собрать все сервисы
docker compose build

# Собрать конкретный сервис без кеша
docker compose build --no-cache auth-service

# Запустить все сервисы
docker compose up -d

# Запустить конкретный сервис
docker compose up -d auth-service

# Пересобрать и запустить
docker compose up -d --build
```

**Мониторинг**:
```bash
# Посмотреть логи всех сервисов
docker compose logs -f

# Логи конкретного сервиса
docker compose logs -f auth-service

# Статус сервисов
docker compose ps

# Использование ресурсов
docker stats
```

**Остановка и очистка**:
```bash
# Остановить все сервисы
docker compose down

# Остановить и удалить volumes (ПОТЕРЯ ДАННЫХ!)
docker compose down -v

# Перезапустить сервис
docker compose restart auth-service
```

---

## 🔄 GITHUB ACTIONS CI/CD

### Workflow файлы

**1. CI Pipeline (.github/workflows/ci.yml)**
```yaml
name: CI - Build and Test

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install dependencies
        run: npm install
      - name: Run tests
        run: npm test
      - name: Build project
        run: npm run build
```

**2. Docker Build Pipeline (.github/workflows/docker-build.yml)**
```yaml
name: Docker Build

on:
  push:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2
      - name: Build services
        run: docker compose build
```

**Почему GitHub Actions?**
- Автоматизация сборки при каждом коммите
- Запуск тестов перед мержем
- Проверка работоспособности Docker образов
- Интеграция с GitHub (нативная поддержка)

**Возможные улучшения**:
- Автоматический деплой на сервер
- Публикация образов в Docker Hub / GitHub Registry
- Сканирование безопасности образов
- Автоматическое создание релизов

---

## 🚨 ТРУДНОСТИ И РЕШЕНИЯ

### 1. **Проблема: Ошибка "Cannot find module 'jsonwebtoken'"**

**Причина**: В `package.json` была указана несуществующая версия `jsonwebtoken@^9.1.2`

**Решение**:
```json
// НЕПРАВИЛЬНО
"jsonwebtoken": "^9.1.2"  // Эта версия не существует

// ПРАВИЛЬНО
"jsonwebtoken": "^9.0.2"  // Актуальная версия
```

**Урок**: Всегда проверять версии пакетов на npmjs.com перед добавлением

**Команды для диагностики**:
```bash
# Проверить доступные версии пакета
npm view jsonwebtoken versions

# Пересобрать образ без кеша
docker compose build --no-cache order-service
```

### 2. **Проблема: Prisma миграции не применяются в Docker**

**Причина**: Миграции не запускаются автоматически при старте контейнера

**Решение**: Добавить команду миграции в CMD
```dockerfile
CMD ["sh", "-c", "npx prisma migrate deploy && npm start"]
```

**Альтернативное решение**: Использовать docker-compose healthcheck
```yaml
command: >
  sh -c "npx prisma migrate deploy && 
         npx prisma generate && 
         npm start"
```

### 3. **Проблема: Сервисы не видят друг друга**

**Причина**: Неправильная настройка Docker networks

**Решение**: Убедиться что все сервисы в одной сети
```yaml
services:
  auth-service:
    networks:
      - eapp-network
  catalog-service:
    networks:
      - eapp-network
```

**Проверка связи**:
```bash
# Зайти в контейнер
docker compose exec auth-service sh

# Проверить связь с другим сервисом
ping catalog-service
curl http://catalog-service:3002/health
```

### 4. **Проблема: База данных недоступна при старте сервиса**

**Причина**: Сервис стартует быстрее чем MySQL успевает инициализироваться

**Решение 1**: Health check для MySQL
```yaml
mysql:
  healthcheck:
    test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
    interval: 10s
    timeout: 5s
    retries: 5
```

**Решение 2**: Retry логика в коде
```javascript
async function connectDB(retries = 5) {
  for (let i = 0; i < retries; i++) {
    try {
      await prisma.$connect();
      console.log('✅ Database connected');
      return;
    } catch (error) {
      console.log(`⏳ Retry ${i + 1}/${retries}...`);
      await new Promise(resolve => setTimeout(resolve, 5000));
    }
  }
  throw new Error('Failed to connect to database');
}
```

### 5. **Проблема: Конфликт портов при локальной разработке**

**Причина**: Порты 3000-3007 могут быть заняты другими приложениями

**Решение**: Изменить маппинг портов в docker-compose.yml
```yaml
ports:
  - "13001:3001"  # Внешний:Внутренний
```

**Проверка занятых портов**:
```bash
# Windows
netstat -ano | findstr :3001

# Linux/Mac
lsof -i :3001
```

### 6. **Проблема: CORS ошибки между frontend и gateway**

**Причина**: Неправильная настройка CORS в gateway

**Решение**: Правильная CORS конфигурация
```javascript
const cors = require('cors');

app.use(cors({
  origin: process.env.FRONTEND_URL || 'http://localhost:3000',
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH'],
  allowedHeaders: ['Content-Type', 'Authorization']
}));
```

### 7. **Проблема: JWT токены не проходят валидацию между сервисами**

**Причина**: Разные `JWT_SECRET` в разных сервисах

**Решение**: Централизованный секрет через environment
```yaml
# docker-compose.yml
x-common-env: &common-env
  JWT_SECRET: "your-super-secret-key-12345"

services:
  auth-service:
    environment:
      <<: *common-env
  order-service:
    environment:
      <<: *common-env
```

---

## 🎓 ВОЗМОЖНЫЕ ВОПРОСЫ НА ЗАЩИТЕ

### Вопросы по Микросервисам

**Q1: Почему вы выбрали микросервисную архитектуру, а не монолит?**

**Ответ**: 
- **Независимое масштабирование**: catalog-service нагружен больше чем order-service
- **Независимое развертывание**: можно обновить auth-service не трогая остальные
- **Изоляция отказов**: если упадет analytics-service, заказы продолжат работать
- **Технологическая гибкость**: можем использовать разные БД для разных сервисов
- **Параллельная разработка**: разные команды могут работать над разными сервисами

**Q2: Как микросервисы общаются между собой?**

**Ответ**:
- **Синхронное общение**: HTTP REST API через внутреннюю Docker сеть
- **Пример**: order-service делает HTTP запрос к inventory-service для проверки наличия товара
- **Будущее улучшение**: Добавить асинхронное общение через RabbitMQ/Kafka для событий

**Q3: Что такое API Gateway и зачем он нужен?**

**Ответ**:
- **Единая точка входа**: клиент обращается только к gateway:8000
- **Маршрутизация**: gateway перенаправляет запросы к нужным микросервисам
- **Аутентификация**: проверка JWT токенов в одном месте
- **Rate limiting**: защита от DDoS атак
- **Логирование**: централизованные логи всех запросов

**Q4: Как вы обеспечиваете согласованность данных между микросервисами?**

**Ответ**:
- **Сейчас**: eventual consistency (возможная несогласованность)
- **Транзакции**: используем database transactions внутри одного сервиса
- **Компенсирующие транзакции**: если заказ не создался, отменяем резервирование товара
- **Идемпотентность**: повторные запросы с одинаковым ID дают одинаковый результат

**Q5: Что такое Service Discovery и нужен ли он вам?**

**Ответ**:
- **Сейчас**: Используем статическое определение через имена сервисов в Docker
- **Docker DNS**: автоматически резолвит `catalog-service` в IP адрес
- **Для production**: нужен Consul/Eureka для динамического обнаружения сервисов
- **Load balancing**: потребуется при масштабировании (несколько реплик сервиса)

### Вопросы по Docker

**Q6: Объясните разницу между docker-compose.yml и Dockerfile**

**Ответ**:
- **Dockerfile**: инструкции для создания одного образа (как собрать приложение)
- **docker-compose.yml**: оркестрация нескольких контейнеров (как запустить систему)
- **Аналогия**: Dockerfile = рецепт одного блюда, docker-compose = меню всего ужина

**Q7: Что такое Docker volumes и зачем они нужны?**

**Ответ**:
- **Персистентность данных**: данные БД сохраняются после перезапуска контейнера
- **В проекте**: `mysql_data` volume хранит базы данных
- **Без volume**: при удалении контейнера все данные потеряются
- **Типы**: named volumes (управляются Docker), bind mounts (папка хоста)

**Q8: Объясните Docker networks в вашем проекте**

**Ответ**:
- **Bridge network** (`eapp-network`): изолированная сеть для всех сервисов
- **Внутренний DNS**: сервисы обращаются друг к другу по имени
- **Безопасность**: сервисы не доступны извне, только через проброшенные порты
- **Коммуникация**: auth-service:3001 доступен внутри сети, но не с хоста

**Q9: Что такое multi-stage build и почему вы его не используете?**

**Ответ**:
- **Multi-stage**: создание промежуточных образов для сборки
- **Преимущества**: меньший размер финального образа
- **Почему не используем**: упрощение Dockerfile для учебного проекта
- **Пример улучшения**:
```dockerfile
# Stage 1: Build
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Stage 2: Production
FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
CMD ["node", "dist/server.js"]
```

**Q10: Как вы управляете секретами в Docker?**

**Ответ**:
- **Сейчас**: environment variables в docker-compose.yml (небезопасно для production)
- **Для production**: Docker Secrets или внешний Vault (HashiCorp)
- **Best practice**: использовать .env файлы не закоммиченные в Git
- **Альтернатива**: AWS Secrets Manager, Azure Key Vault

### Вопросы по GitHub Actions

**Q11: Опишите ваш CI/CD пайплайн**

**Ответ**:
```
[Git Push] → [GitHub Actions]
    ↓
[Checkout Code] → [Setup Node] → [Install Deps]
    ↓
[Run Tests] → [Build Project]
    ↓
[Build Docker Images]
    ↓
[Push to Registry] (будущее)
    ↓
[Deploy to Server] (будущее)
```

**Q12: Что происходит при push в main branch?**

**Ответ**:
1. Триггерится workflow `ci.yml`
2. GitHub Actions запускает Ubuntu контейнер
3. Устанавливается Node.js 18
4. Устанавливаются зависимости (`npm install`)
5. Запускаются тесты (`npm test`)
6. Билдится проект (`npm run build`)
7. Триггерится `docker-build.yml`
8. Собираются все Docker образы
9. Если все успешно - статус ✅, иначе ❌

**Q13: Как бы вы улучшили CI/CD?**

**Ответ**:
1. **Кеширование зависимостей**: ускорение сборки
```yaml
- uses: actions/cache@v3
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
```

2. **Публикация в Docker Registry**:
```yaml
- name: Push to Docker Hub
  run: |
    docker login -u ${{ secrets.DOCKER_USERNAME }} -p ${{ secrets.DOCKER_PASSWORD }}
    docker push myapp/auth-service:latest
```

3. **Автоматический деплой**:
```yaml
- name: Deploy to production
  run: |
    ssh user@server 'cd /app && docker compose pull && docker compose up -d'
```

4. **Security scanning**: Trivy для проверки уязвимостей
5. **Slack notifications**: уведомления о статусе деплоя

**Q14: Что такое GitHub Actions Secrets и как вы их используете?**

**Ответ**:
- **Secrets**: зашифрованные переменные в GitHub
- **Использование**: `${{ secrets.SECRET_NAME }}`
- **Примеры**: `DOCKER_PASSWORD`, `SSH_PRIVATE_KEY`, `API_TOKEN`
- **Настройка**: Settings → Secrets and variables → Actions
- **Безопасность**: никогда не выводятся в логи

---

## 🛠️ КОМАНДЫ ДЛЯ ДЕМОНСТРАЦИИ

### Полный запуск проекта
```bash
# 1. Клонировать репозиторий
git clone <repo-url>
cd eapp_micro

# 2. Создать .env файлы (если нужно)
cp .env.example .env

# 3. Собрать все сервисы
docker compose build

# 4. Запустить всю систему
docker compose up -d

# 5. Проверить статус
docker compose ps

# 6. Посмотреть логи
docker compose logs -f

# 7. Проверить работу API
curl http://localhost:8000/health
```

### Проверка работы сервисов
```bash
# Auth Service
curl -X POST http://localhost:8000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"123456","name":"Test User"}'

# Catalog Service
curl http://localhost:8000/api/products

# Order Service (с токеном)
curl -X POST http://localhost:8000/api/orders \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"items":[{"productId":"123","quantity":2}]}'
```

### Отладка проблем
```bash
# Зайти внутрь контейнера
docker compose exec auth-service sh

# Проверить переменные окружения
docker compose exec auth-service env

# Проверить доступность другого сервиса
docker compose exec auth-service ping catalog-service

# Пересоздать контейнер
docker compose up -d --force-recreate auth-service

# Посмотреть использование ресурсов
docker stats

# Проверить сеть
docker network inspect eapp_micro_eapp-network
```

### База данных
```bash
# Подключиться к MySQL
docker compose exec mysql mysql -uroot -ppassword

# Посмотреть базы данных
SHOW DATABASES;

# Использовать конкретную БД
USE eapp_auth;

# Посмотреть таблицы
SHOW TABLES;

# Посмотреть пользователей
SELECT * FROM User;
```

### GitHub Actions
```bash
# Проверить статус последнего workflow
gh run list

# Посмотреть логи workflow
gh run view <run-id> --log

# Запустить workflow вручную (если настроено)
gh workflow run ci.yml
```

---

## 📊 МЕТРИКИ ПРОЕКТА

**Статистика**:
- **Микросервисов**: 12 (auth, catalog, inventory, order, merchant, notification, analytics, user, payment, shipping, review, wishlist)
- **Вспомогательных сервисов**: 3 (gateway, frontend, mysql)
- **Всего контейнеров**: 15
- **Endpoints**: ~80+ API endpoints
- **Баз данных**: 12 отдельных БД (одна на сервис)
- **Lines of Code**: ~25,000+

**Технологии**:
- **Backend**: Node.js, Express.js
- **Frontend**: Next.js 14, React, TypeScript
- **Database**: MySQL, Prisma ORM
- **Real-time**: Socket.IO
- **Authentication**: JWT
- **Containerization**: Docker, Docker Compose
- **CI/CD**: GitHub Actions
- **API Design**: REST

---

## 🎯 КЛЮЧЕВЫЕ МОМЕНТЫ ДЛЯ ЗАЩИТЫ

### Что подчеркнуть:

1. **Микросервисная архитектура**:
   - Четкое разделение ответственности
   - Независимое масштабирование
   - Изоляция отказов

2. **Docker**:
   - Контейнеризация всех сервисов
   - Docker Compose для оркестрации
   - Правильная настройка networks и volumes

3. **API Gateway**:
   - Единая точка входа
   - Централизованная аутентификация
   - Логирование и мониторинг

4. **CI/CD**:
   - Автоматическая сборка при каждом push
   - Тестирование перед мержем
   - Docker build в пайплайне

5. **Безопасность**:
   - JWT токены для аутентификации
   - Хеширование паролей (bcrypt)
   - CORS настройки
   - Environment variables для секретов

6. **Persistence**:
   - Docker volumes для БД
   - Prisma migrations для версионирования схемы
   - Отдельные БД для каждого сервиса

### Чего избегать говорить:

❌ "Я не знаю почему это работает"
✅ "Это работает потому что..."

❌ "Мы просто скопировали код из интернета"
✅ "Мы изучили best practices и адаптировали под наш проект"

❌ "У нас есть баги, но мы не успели их исправить"
✅ "Мы идентифицировали области для улучшения: ..."

---

## 🚀 ВОЗМОЖНЫЕ УЛУЧШЕНИЯ (для впечатления)

1. **Service Mesh**: Istio для управления inter-service коммуникацией
2. **Message Queue**: RabbitMQ/Kafka для асинхронных событий
3. **Monitoring**: Prometheus + Grafana для метрик
4. **Logging**: ELK Stack (Elasticsearch, Logstash, Kibana)
5. **Tracing**: Jaeger для distributed tracing
6. **Load Balancing**: NGINX для распределения нагрузки
7. **Caching**: Redis для кеширования частых запросов
8. **Testing**: Integration tests, E2E tests
9. **Documentation**: Swagger/OpenAPI для API документации
10. **Security**: Rate limiting, API keys, OAuth2

---

## 📝 ФИНАЛЬНЫЙ ЧЕКЛИСТ ПЕРЕД ЗАЩИТОЙ

- [ ] Все сервисы запускаются без ошибок
- [ ] Docker Compose работает корректно
- [ ] GitHub Actions пайплайны успешны (зеленые галочки)
- [ ] Можно продемонстрировать базовые операции (регистрация, создание заказа)
- [ ] Понимаю как работает каждый микросервис
- [ ] Могу объяснить архитектурные решения
- [ ] Знаю команды Docker для отладки
- [ ] Могу показать логи сервисов
- [ ] Понимаю flow данных через систему
- [ ] Готов к вопросам о масштабировании и безопасности

---

**Удачи на защите! 🎓**
