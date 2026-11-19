## Визуальные модели (Mermaid)

### ER-диаграмма концептуальной модели данных

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : "оформляет"
    ORDER ||--|{ ORDER_ITEM : "содержит"
    PRODUCT ||--o{ ORDER_ITEM : "входит в"
    STORE ||--o{ INVENTORY : "хранит"
    PRODUCT ||--o{ INVENTORY : "учитывается в"
    SUPPLIER ||--o{ PRODUCT : "поставляет"

    CUSTOMER {
        uuid id PK
        string full_name
        string phone
        string email
        int bonus_balance
    }
    ORDER {
        uuid id PK
        uuid customer_id FK
        datetime created_at
        decimal total_amount
        string status
        string delivery_type
    }
    PRODUCT {
        uuid id PK
        string isbn
        string title
        decimal price
    }
    INVENTORY {
        uuid store_id FK
        uuid product_id FK
        int quantity
    }
```

### Sequence-диаграмма: Оформление заказа и резервирование

```mermaid
sequenceDiagram
    actor Client as Клиент
    participant Front as Витрина (React)
    participant Core as Ядро ОАСУЗ
    participant WMS as Складская WMS (Kafka)
    participant Pay as Эквайринг / СБП

    Client->>Front: Нажимает «Оформить заказ»
    Front->>Core: POST /api/v1/orders (корзина, бонусы)
    Core->>WMS: Проверка и резерв остатков
    WMS-->>Core: Подтверждение резерва (OK)
    Core->>Pay: Инициализация платежа
    Pay-->>Client: Ссылка / QR на оплату
    Client->>Pay: Оплачивает заказ
    Pay-->>Core: Webhook: Оплата прошла
    Core-->>Client: Уведомление со статусом заказа
```
