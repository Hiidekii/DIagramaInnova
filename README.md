```mermaid
graph LR
  %% ===== Clients / Edge =====
  subgraph Clients
    W[Web App - React]:::client
    M[Mobile App - Flutter]:::client
  end

  W --> DNS
  M --> DNS
  DNS --> CDN[CDN + Static Assets]
  CDN --> LB[Load Balancer]
  LB --> APIGW[API Gateway\nAuth/JWT, Rate limiting, TLS, Logging]

  %% ===== Core Services =====
  subgraph CoreServices
    USER[User Service\nRegistro/Login]:::svc
    PROD[Product Service\nCatálogo]:::svc
    CART[Cart Service\nCarrito]:::svc
    ORDER[Order Service\nPedidos]:::svc
    INV[Inventory Service\nStock]:::svc
    SEARCH[Search Service\nBúsqueda]:::svc
  end

  APIGW --> USER
  APIGW --> PROD
  APIGW --> CART
  APIGW --> ORDER
  APIGW --> INV
  APIGW --> SEARCH

  %% ===== Data Layer =====
  subgraph DataStores
    RDB[(PostgreSQL/MySQL\nUsuarios, Pedidos, Stock)]:::db
    DOC[(MongoDB\nCatálogo flexible)]:::db
    REDIS[(Redis Cache\nCarrito, datos calientes)]:::cache
    OBJ[(Object Storage/S3\nImágenes de productos)]:::store
    ES[(Elasticsearch\nBúsqueda avanzada)]:::future
  end

  USER --> RDB
  ORDER --> RDB
  INV --> RDB
  CART <--> REDIS
  PROD --> DOC
  SEARCH --> RDB
  PROD --> OBJ
  CDN <--> OBJ

  %% ===== Async / Integrations =====
  subgraph Integrations
    MQ((Message Broker\nKafka/RabbitMQ)):::future
    PAY[(Payment Gateway)]:::future
    LOGI[(Logistics/Delivery API)]:::future
    NOTIF[(Notifications\nSMS/WhatsApp/Email)]:::future
  end

  ORDER -. eventos .-> MQ
  INV -. consume .-> MQ
  MQ -.-> NOTIF
  ORDER -. opción futura .-> PAY
  ORDER -. tracking .-> LOGI

  %% ===== Observability =====
  subgraph Ops
    METRICS[(Metrics & Logs\nPrometheus/Grafana/ELK)]:::ops
    BACKUP[(Backups programados)]:::ops
  end

  APIGW --> METRICS
  USER --> METRICS
  PROD --> METRICS
  CART --> METRICS
  ORDER --> METRICS
  INV --> METRICS
  SEARCH --> METRICS
  RDB --> BACKUP
  DOC --> BACKUP

  %% ===== Styles =====
  classDef client fill:#fff,stroke:#f97316,stroke-width:1.5;
  classDef svc fill:#fff,stroke:#0ea5e9,stroke-width:1.5;
  classDef db fill:#fff,stroke:#16a34a,stroke-width:1.5;
  classDef cache fill:#fff,stroke:#22c55e,stroke-dasharray: 3 3,stroke-width:1.5;
  classDef store fill:#fff,stroke:#64748b,stroke-width:1.5;
  classDef future fill:#fff,stroke:#9333ea,stroke-dasharray: 5 5,stroke-width:1.5;
  classDef ops fill:#fff,stroke:#475569,stroke-width:1.5;
```
