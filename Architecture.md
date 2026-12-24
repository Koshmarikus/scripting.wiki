# Архитектура и логическая модель данных (АС ЧГ-ОАСУЗ)

Раздел содержит проектирование логической структуры базы данных (приведённой к 3НФ), визуальные схемы (ER, DFD, Sequence) и спецификацию JSON-пакетов интеграции для системы **«Читай-город Экспресс»**.

---

## 1. ER-диаграмма логической модели данных

Модель спроектирована на основе функциональных требований ТЗ (F1–F7) и прототипа клиентского интерфейса (экраны авторизации, каталога, корзины, оформления заказа и возврата товара).

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : "оформляет (1:N)"
    CUSTOMER ||--o{ CART_ITEM : "добавляет в корзину (1:N)"
    CUSTOMER ||--o{ REVIEW : "оставляет (1:N)"
    ORDER ||--|{ ORDER_ITEM : "содержит (1:N)"
    ORDER ||--o{ RETURN_REQUEST : "имеет возврат (1:N)"
    PRODUCT ||--o{ ORDER_ITEM : "входит в заказ (1:N)"
    PRODUCT ||--o{ CART_ITEM : "лежит в корзине (1:N)"
    PRODUCT ||--o{ INVENTORY : "учитывается в (1:N)"
    PRODUCT ||--o{ REVIEW : "получает (1:N)"
    STORE ||--o{ INVENTORY : "хранит остатки (1:N)"
    SUPPLIER ||--o{ PRODUCT : "поставляет (1:N)"

    CUSTOMER {
        uuid id PK "Первичный ключ"
        varchar full_name "Имя пользователя"
        varchar phone UK "Телефон (уникальный)"
        varchar password_hash "Хэш пароля"
        int bonus_balance "Баланс Читай-бонусов"
        boolean is_guest "Флаг гостевой сессии"
    }
    PRODUCT {
        uuid id PK "Первичный ключ"
        uuid supplier_id FK "Внешний ключ поставщика"
        varchar isbn UK "Артикул / ISBN"
        varchar title "Название книги"
        varchar author "Автор"
        text description "Аннотация"
        varchar category "Раздел (Новинки, Популярное)"
        decimal price "Текущая цена"
    }
    STORE {
        uuid id PK "Первичный ключ"
        varchar name "Название точки / склада"
        varchar address "Физический адрес"
        varchar type "Тип (Магазин / Склад)"
    }
    INVENTORY {
        uuid id PK "Первичный ключ"
        uuid store_id FK "Ссылка на точку"
        uuid product_id FK "Ссылка на книгу"
        int quantity "Доступный остаток (шт.)"
    }
    CART_ITEM {
        uuid id PK "Первичный ключ"
        uuid customer_id FK "Ссылка на клиента"
        uuid product_id FK "Ссылка на книгу"
        int quantity "Количество в корзине"
    }
    ORDER {
        uuid id PK "Номер заказа"
        uuid customer_id FK "Ссылка на клиента"
        timestamp created_at "Дата и время создания"
        varchar delivery_method "Способ получения (Самовывоз / Курьер)"
        decimal delivery_cost "Стоимость доставки"
        varchar payment_method "Способ оплаты (Карта онлайн / СБП)"
        int bonuses_spent "Списанные бонусы"
        decimal total_amount "Итоговая сумма к оплате"
        varchar status "Статус (Принят, Оплачен, Доставлен)"
    }
    ORDER_ITEM {
        uuid id PK "Первичный ключ"
        uuid order_id FK "Ссылка на заказ"
        uuid product_id FK "Ссылка на книгу"
        int quantity "Количество экземпляров"
        decimal price_at_purchase "Цена на момент покупки"
    }
    RETURN_REQUEST {
        uuid id PK "ID заявки на возврат"
        uuid order_id FK "Ссылка на заказ"
        varchar reason "Причина (Повреждена обложка / Не тот товар / Передумал)"
        varchar refund_method "Способ возврата (На банковскую карту)"
        varchar status "Статус возврата (Создан / Одобрен / Выполнен)"
        timestamp created_at "Дата оформления возврата"
    }
    SUPPLIER {
        uuid id PK "Первичный ключ"
        varchar company_name "Наименование поставщика"
        varchar inn UK "ИНН"
    }
    REVIEW {
        uuid id PK "Первичный ключ"
        uuid customer_id FK "Ссылка на клиента"
        uuid product_id FK "Ссылка на книгу"
        int rating "Оценка (1-5)"
        text comment "Текст отзыва"
    }
```

---

## 2. Логическая структура БД и нормализация (1НФ–3НФ)

Модель данных спроектирована для СУБД **PostgreSQL 16+** (ADR-001) и соответствует третьей нормальной форме:
* **1НФ:** Все атрибуты атомарны (например, адрес, телефон и ФИО разделены; состав заказа вынесен из массива в отдельную таблицу `ORDER_ITEM`). Повторяющиеся группы отсутствуют.
* **2НФ:** Каждая таблица имеет суррогатный первичный ключ (`id` типа `UUID`), все неключевые атрибуты полностью зависят от него. Связь «многие-ко-многим» (`M:N`) между заказами и книгами декомпозирована через сущность `ORDER_ITEM`.
* **3НФ:** Транзитивные зависимости исключены. Например, цена книги на момент покупки (`price_at_purchase`) фиксируется в `ORDER_ITEM`, чтобы изменение цены в каталоге (`PRODUCT.price`) не искажало историю прошлых заказов.

### Спецификация основных таблиц (для переноса в Low-Code и PostgreSQL)

| Таблица | Поле | Тип данных | Ключ / Ограничение | Описание |
| :--- | :--- | :--- | :--- | :--- |
| **CUSTOMER** | `id` | `UUID` | `PK` | Уникальный идентификатор клиента |
| | `full_name` | `VARCHAR(150)` | `NOT NULL` | Имя клиента |
| | `phone` | `VARCHAR(20)` | `UNIQUE, NOT NULL` | Номер телефона для входа |
| | `bonus_balance` | `INTEGER` | `DEFAULT 0` | Баланс бонусных баллов |
| **PRODUCT** | `id` | `UUID` | `PK` | Идентификатор книги |
| | `supplier_id` | `UUID` | `FK -> SUPPLIER.id` | Поставщик издания |
| | `title` | `VARCHAR(255)` | `NOT NULL` | Название книги |
| | `author` | `VARCHAR(150)` | `NOT NULL` | Автор |
| | `price` | `DECIMAL(10,2)` | `NOT NULL` | Розничная цена (₽) |
| **ORDER** | `id` | `UUID` | `PK` | Номер заказа |
| | `customer_id` | `UUID` | `FK -> CUSTOMER.id` | Клиент, оформивший заказ |
| | `delivery_method` | `VARCHAR(50)` | `NOT NULL` | Самовывоз или Курьер |
| | `bonuses_spent` | `INTEGER` | `DEFAULT 0` | Списанные баллы |
| | `total_amount` | `DECIMAL(10,2)` | `NOT NULL` | Итоговая сумма к оплате |
| | `status` | `VARCHAR(30)` | `NOT NULL` | Статус заказа |
| **ORDER_ITEM** | `id` | `UUID` | `PK` | Идентификатор позиции |
| | `order_id` | `UUID` | `FK -> ORDER.id` | Ссылка на заказ |
| | `product_id` | `UUID` | `FK -> PRODUCT.id` | Ссылка на книгу |
| | `quantity` | `INTEGER` | `NOT NULL` | Количество штук |
| | `price_at_purchase`| `DECIMAL(10,2)` | `NOT NULL` | Зафиксированная цена покупки |
| **RETURN_REQUEST**| `id` | `UUID` | `PK` | Идентификатор заявки на возврат |
| | `order_id` | `UUID` | `FK -> ORDER.id` | Заказ, по которому идёт возврат |
| | `reason` | `VARCHAR(100)` | `NOT NULL` | Причина возврата из UI |
| | `status` | `VARCHAR(30)` | `NOT NULL` | Статус обработки возврата |

---

## 3. Диаграмма потоков данных (DFD)

Схема описывает движение данных между внешними сущностями (Клиент, Складская WMS, Платёжный шлюз), процессами системы и хранилищами данных.

```mermaid
flowchart LR
    Client([Клиент / Витрина])
    PayGW([Эквайринг / СБП])
    WMS([Складская WMS])

    P1((1.0 Поиск и<br/>корзина))
    P2((2.0 Оформление<br/>и оплата заказа))
    P3((3.0 Управление<br/>запасами))
    P4((4.0 Оформление<br/>возврата))

    DB_Prod[(D1: Каталог и<br/>Остатки)]
    DB_Ord[(D2: Заказы и<br/>Возвраты)]
    DB_Cust[(D3: Клиенты и<br/>Бонусы)]

    Client -->|Запрос поиска / товар| P1
    DB_Prod -->|Данные книг и наличие| P1
    P1 -->|Актуальная корзина| Client

    Client -->|Данные заказа и списание бонусов| P2
    P2 -->|Резервирование остатков| P3
    P2 -->|Запрос на оплату| PayGW
    PayGW -->|Webhook: статус оплаты| P2
    P2 -->|Запись заказа| DB_Ord
    P2 -->|Списание/начисление баллов| DB_Cust
    P2 -->|Чек и статус заказа| Client

    P3 <-->|Обмен дельтами Kafka| WMS
    P3 <-->|Обновление остатков| DB_Prod

    Client -->|Заявка и причина возврата| P4
    DB_Ord <-->|Проверка заказа и запись возврата| P4
    P4 -->|Запрос на возврат средств| PayGW
    P4 -->|Возврат бонусов| DB_Cust
```

---

## 4. Спецификация JSON-пакетов интеграции

Для взаимодействия витрины с ядром системы (REST API) и асинхронного обмена со складом (Apache Kafka, ADR-002) используются стандартизированные JSON-пакеты.

### 4.1. Запрос на создание заказа (`POST /api/v1/orders`)
Отправляется с экрана «Оформление заказа» при нажатии кнопки оплаты.

```json
{
  "request_id": "req-98f1a2b4-2026",
  "customer_id": "550e8400-e29b-41d4-a716-446655440000",
  "delivery": {
    "method": "courier",
    "address": "г. Москва, ул. Тверская, д. 12, кв. 45",
    "cost": 199.00
  },
  "payment": {
    "method": "bank_card_online",
    "bonuses_spent": 150
  },
  "items": [
    {
      "product_id": "a1b2c3d4-0001-4000-8000-000000000001",
      "title": "Оно",
      "quantity": 1,
      "price": 450.00
    },
    {
      "product_id": "a1b2c3d4-0002-4000-8000-000000000002",
      "title": "Сияние",
      "quantity": 1,
      "price": 320.00
    }
  ],
  "total_amount": 819.00
}
```

### 4.2. Событие резервирования остатков для WMS (Топик Kafka: `wms.inventory.reserve`)
Публикуется ядром заказов после подтверждения заказа для списания товаров на складе или в розничном магазине.

```json
{
  "event_type": "ORDER_RESERVED",
  "timestamp": "2026-12-24T14:30:00Z",
  "order_id": "ord-10482",
  "store_id": "msk-store-014",
  "reserved_items": [
    {
      "isbn": "978-5-17-082345-1",
      "product_id": "a1b2c3d4-0001-4000-8000-000000000001",
      "quantity": 1
    },
    {
      "isbn": "978-5-17-091234-8",
      "product_id": "a1b2c3d4-0002-4000-8000-000000000002",
      "quantity": 1
    }
  ]
}
```

### 4.3. Запрос на оформление возврата (`POST /api/v1/returns`)
Отправляется с экрана «Оформление возврата» при выборе причины возврата товара.

```json
{
  "order_id": "ord-207054321",
  "customer_id": "550e8400-e29b-41d4-a716-446655440000",
  "reason": "damaged_cover_on_delivery",
  "reason_label": "Повреждена обложка при доставке",
  "refund_method": "original_payment_card",
  "refund_amount": 819.00
}
```
### 4.4. Примеры ответов API, статус-коды и формат ошибок

Взаимодействие по REST API использует заголовки `Content-Type: application/json` и `Authorization: Bearer <token>`.

**Успешное создание заказа (`201 Created`)** — ответ на `POST /api/v1/orders`:
```json
{
  "order_id": "ord-10482",
  "status": "created",
  "total_amount": 819.00,
  "created_at": "2026-12-24T14:30:05Z",
  "links": {
    "self": "/api/v1/orders/ord-10482",
    "payment": "https://chitai-gorod.ru"
  }
}
```

**Получение списка книг (`GET /api/v1/products?category=new`) — ответ `200 OK`:**
```json
{
  "items": [
    {
      "product_id": "a1b2c3d4-0001-4000-8000-000000000001",
      "title": "Оно",
      "author": "Стивен Кинг",
      "price": 450.00,
      "in_stock": true
    }
  ],
  "total": 1
}
```

**Единый формат ошибки (например, `409 Conflict` при нехватке остатков или `400 Bad Request`):**
```json
{
  "error": {
    "code": "OUT_OF_STOCK",
    "message": "Недостаточно экземпляров книги на выбранном складе",
    "field": "items[0].quantity"
  }
}
```

| HTTP-код | Значение в системе АС ЧГ-ОАСУЗ |
| :--- | :--- |
| **200 OK** | Успешное получение каталога, корзины или статуса заказа (`GET`) |
| **201 Created** | Заказ или заявка на возврат успешно созданы (`POST`) |
| **400 Bad Request** | Ошибка валидации данных (неверный формат телефона, отрицательное списание бонусов) |
| **401 / 403** | Клиент не авторизован или пытается получить доступ к чужому заказу (RBAC) |
| **404 Not Found** | Книга или заказ с указанным ID не найдены |
| **409 Conflict** | Конфликт остатков (товар закончился при оформлении) или дубликат возврата |

### 4.5. Связь логической модели БД и JSON-структур (Маппинг)

| Сущность БД | Поле в БД | Ресурс REST API | Ключ в JSON |
| :--- | :--- | :--- | :--- |
| `CUSTOMER` | `id`, `bonus_balance` | `/api/v1/customers/{id}` | `customer_id`, `bonuses_spent` |
| `PRODUCT` | `id`, `title`, `price` | `/api/v1/products` | `product_id`, `title`, `price` |
| `ORDER` | `id`, `delivery_method`, `status` | `/api/v1/orders` | `order_id`, `delivery.method`, `status` |
| `ORDER_ITEM` | `order_id`, `product_id`, `quantity` | Вложенный массив в `/api/v1/orders` | `items[].product_id`, `items[].quantity` |
| `RETURN_REQUEST` | `order_id`, `reason`, `status` | `/api/v1/returns` | `order_id`, `reason`, `status` |

---


## 5. Взаимодействие компонентов (Sequence-диаграмма)

```mermaid
sequenceDiagram
    actor Client as Клиент
    participant Front as Витрина (React)
    participant Core as Ядро ОАСУЗ
    participant WMS as Складская WMS (Kafka)
    participant Pay as Эквайринг / СБП

    Client->>Front: Нажимает «Оплатить 819 ₽»
    Front->>Core: POST /api/v1/orders (корзина, бонусы)
    Core->>WMS: Топик wms.inventory.reserve (резерв остатков)
    WMS-->>Core: Подтверждение резерва (OK)
    Core->>Pay: Инициализация платежа
    Pay-->>Client: Форма оплаты картой / СБП
    Client->>Pay: Подтверждает оплату
    Pay-->>Core: Webhook: Оплата прошла (status: PAID)
    Core-->>Client: Уведомление «Заказ оформлен»
```
### Экспорт таблиц БД (Excel)
* [Клиенты (Customers.xlsx)](tables/Customers.xlsx)
* [Книги (Products.xlsx)](tables/Products.xlsx)
* [Заказы (Orders.xlsx)](tables/Orders.xlsx)
* [Состав заказа (Order_Items.xlsx)](tables/Order_Items.xlsx)
* [Возвраты (Returns.xlsx)](tables/Returns.xlsx)


