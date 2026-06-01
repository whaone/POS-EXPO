# Odoo POS Microservices Architecture

## 1. Ringkasan Konsep Sistem

Sistem POS modular berbasis microservices dengan dukungan offline-first untuk front-end dan cloud-based back-end yang terintegrasi.

```
┌─────────────────────────────────────────────────────────────────┐
│                     API Gateway / Service Mesh                  │
└─────────────────────────────────────────────────────────────────┘
       │              │              │              │
   ┌───▼───┐      ┌───▼───┐     ┌───▼───┐     ┌───▼───┐
   │  POS  │      │ Kasir │     │Booking��     │Loyalty│
   │Service│      │Service│     │Service│     │Service│
   └───────┘      └───────┘     └───────┘     └───────┘
       │              │              │              │
   ┌───▼────────────────────────────────────────────────┐
   │           Shared Infrastructure Layer              │
   │  ┌──────────────┐  ┌──────────┐  ┌─────────────┐ │
   │  │  Message Bus │  │ Databases│  │ File Storage│ │
   │  │  (RabbitMQ)  │  │ (PostgreSQL)  │ (S3/Minio) │ │
   │  └──────────────┘  └──────────┘  └─────────────┘ │
   └───────────────────────────────────────────────────┘
```

---

## 2. Microservices Breakdown

### A. **POS Service** (Front-End + Back-End)
**Responsibilitas:**
- Manajemen transaksi penjualan real-time
- Scan barcode, pembayaran, cetak struk
- Cash control (buka/tutup kas)
- Sinkronisasi offline-first

**Teknologi:**
- Frontend: PWA dengan Vue.js/React + Service Worker + IndexedDB
- Backend: Node.js + Express / Python + FastAPI
- Database: PostgreSQL (relational) + Redis (cache)

**Endpoint API:**
```
POST   /api/v1/pos/transactions       # Buat transaksi
GET    /api/v1/pos/transactions/:id   # Ambil detail transaksi
PUT    /api/v1/pos/transactions/:id   # Update transaksi (parking)
DELETE /api/v1/pos/transactions/:id   # Batalkan transaksi

POST   /api/v1/pos/cash-control/open  # Buka kas
POST   /api/v1/pos/cash-control/close # Tutup kas + audit
GET    /api/v1/pos/cash-control/session/:id
```

---

### B. **Inventory/Stock Service**
**Responsibilitas:**
- Manajemen stok real-time
- Tracking per warehouse/cabang
- Stock adjustment & damage tracking
- Ekspor/impor barang antar gudang

**Teknologi:**
- Backend: Python + FastAPI atau Node.js
- Database: PostgreSQL + Redis

**Endpoint API:**
```
GET    /api/v1/inventory/products              # List produk
GET    /api/v1/inventory/products/:id/stock    # Cek stok
POST   /api/v1/inventory/stock-transfer        # Transfer antar gudang
GET    /api/v1/inventory/stock/by-warehouse    # Stok per cabang
PUT    /api/v1/inventory/products/:id          # Update produk
```

---

### C. **Customer/Loyalty Service** (CRM)
**Responsibilitas:**
- Profil pelanggan
- Loyalty points & rewards
- Pricelists per tipe customer
- Riwayat transaksi pelanggan

**Teknologi:**
- Backend: Node.js + Express / Python + FastAPI
- Database: PostgreSQL + Elasticsearch (search)

**Endpoint API:**
```
GET    /api/v1/customers                       # List pelanggan
POST   /api/v1/customers                       # Daftar pelanggan baru
GET    /api/v1/customers/:id                   # Detail pelanggan
GET    /api/v1/customers/:id/loyalty           # Info loyalty points
POST   /api/v1/customers/:id/loyalty/redeem    # Tukarkan poin
GET    /api/v1/customers/:id/pricelist         # Harga spesial
```

---

### D. **Promotions/Discount Engine Service**
**Responsibilitas:**
- Aturan diskon & promosi
- Kalkulasi discount otomatis
- Markdown pricing (Happy Hour, Expired)
- Conditional discounts (Beli 2 gratis 1)

**Teknologi:**
- Backend: Node.js + Express / Java + Spring Boot
- Database: PostgreSQL + Redis (rule caching)

**Endpoint API:**
```
GET    /api/v1/promotions                      # List promosi aktif
POST   /api/v1/promotions                      # Buat promosi baru
GET    /api/v1/promotions/calculate            # Hitung diskon untuk cart
GET    /api/v1/promotions/eligible/:customer   # Promosi eligible
PUT    /api/v1/promotions/:id                  # Update promosi
```

---

### E. **Booking Service** ⭐ (NEW)
**Responsibilitas:**
- Reservasi produk/slot layanan
- Manajemen jadwal & availability
- Pengingat booking (reminder)
- Integrasi dengan transaksi POS

**Teknologi:**
- Backend: Node.js + Express / Python + FastAPI
- Database: PostgreSQL + Redis (slot availability cache)

**Endpoint API:**
```
GET    /api/v1/bookings                        # List booking
POST   /api/v1/bookings                        # Buat booking baru
GET    /api/v1/bookings/:id                    # Detail booking
PUT    /api/v1/bookings/:id                    # Update booking
DELETE /api/v1/bookings/:id                    # Cancel booking
GET    /api/v1/bookings/available-slots        # Cek slot tersedia
POST   /api/v1/bookings/:id/remind             # Kirim reminder
```

---

### F. **Payment Service**
**Responsibilitas:**
- Proses pembayaran (cash, QRIS, kartu kredit)
- Split payment (tunai + QRIS)
- Integrasi gateway pembayaran
- Reconciliation

**Teknologi:**
- Backend: Node.js + Express / Python
- Database: PostgreSQL + Kafka (audit trail)

**Endpoint API:**
```
POST   /api/v1/payments/process                # Proses pembayaran
GET    /api/v1/payments/:id                    # Status pembayaran
POST   /api/v1/payments/split                  # Split payment
POST   /api/v1/payments/webhook                # Callback dari gateway
```

---

### G. **Analytics/Dashboard Service**
**Responsibilitas:**
- Laporan penjualan & produk
- Analisis performance kasir
- Dashboard real-time
- Export laporan (PDF/Excel)

**Teknologi:**
- Backend: Node.js + Express / Python
- Database: Data warehouse (ClickHouse / BigQuery)
- Visualization: Grafana, Superset, atau custom dashboard

**Endpoint API:**
```
GET    /api/v1/analytics/sales                 # Laporan penjualan
GET    /api/v1/analytics/products              # Produk fast/slow moving
GET    /api/v1/analytics/salesperson           # Performa kasir
GET    /api/v1/analytics/dashboard             # Dashboard overview
POST   /api/v1/analytics/export                # Export laporan
```

---

## 3. Shared Infrastructure & Cross-Cutting Concerns

### A. **API Gateway** (Kong / Traefik / AWS API Gateway)
- Authentication & Authorization (JWT, OAuth2)
- Rate limiting
- Request/response logging
- Load balancing

### B. **Message Broker** (RabbitMQ / Kafka)
- Event-driven communication antar services
- Async task processing
- Audit logging

**Event Types:**
```
transaction.created        → Trigger inventory update, loyalty points
transaction.completed      → Trigger analytics, receipt printing
transaction.parked         → Notify other services
customer.registered        → Initialize loyalty account
stock.updated              → Notify POS untuk real-time sync
booking.created            → Send reminder notification
payment.processed          → Update transaction status
```

### C. **Authentication Service** (Keycloak / Auth0)
- SSO untuk multiple applications
- Role-based access control (RBAC)
- User management

### D. **Notification Service**
- Email notifications
- SMS/WhatsApp (booking reminders)
- Push notifications

### E. **Database Strategy**
```
┌──────────────────────────────────────────────┐
│      Shared PostgreSQL Cluster               │
├──────────────────────────────────────────────┤
│ pos_db         │ inventory_db   │ customer_db│
│ transactions   │ products       │ customers  │
│ receipts       │ warehouses     │ loyalty    │
│                │ stock          │ addresses  │
├──────────────────────────────────────────────┤
│      Redis Cluster (Cache & Session)         │
├──────────────────────────────────────────────┤
│ pos:cache              │ inventory:cache     │
│ session:user:*         │ stock:availability  │
│ loyalty:points:*       │ promotion:rules     │
└──────────────────────────────────────────────┘
```

---

## 4. Offline-First POS Front-End Strategy

```
Frontend (Browser/PWA)
├── UI Layer (Vue.js/React)
├── Service Worker (Sync & Cache)
├── IndexedDB/PouchDB (Local Storage)
└── Sync Engine
    ├── Detect online/offline
    ├── Queue transactions offline
    ├── Sync when connection restored
    └── Conflict resolution
```

**Flow:**
1. **Online:** Transaksi langsung ke Backend
2. **Offline:** Simpan ke IndexedDB + local log
3. **Reconnect:** Trigger sync, batch upload transaksi
4. **Conflict:** Server wins, atau merge logic

---

## 5. Multi-Shop & Multi-Warehouse Management

### A. **Tenant/Organization Structure**
```sql
organizations
├── id (UUID)
├── name
├── settings (JSON)
└── branches[]
    ├── id
    ├── name
    ├── location
    ├── warehouse_id
    └── pos_terminals[]
        ├── id
        ├── branch_id
        ├── name
        └── last_sync
```

### B. **Real-Time Stock Query Across Branches**

```
POS Terminal A → Stock Service
↓
Query: SELECT * FROM stock WHERE product_id = X AND warehouse_id IN (A, B, C)
↓
Return: {
  warehouse_a: 5 units,
  warehouse_b: 12 units,
  central_warehouse: 100 units
}
↓
Display: Kasir bisa lihat "Stok di cabang lain: 12 unit"
```

---

## 6. Booking Service - Detailed Design

### A. **Booking Types**
1. **Product Reservation** (Pre-order)
2. **Service Slot Booking** (Barber, Salon, Laundry)
3. **Delivery Booking** (Pengiriman barang)

### B. **Data Model**

```sql
bookings
├── id (UUID)
├── customer_id (FK)
├── booking_type (ENUM: product, service, delivery)
├── status (ENUM: pending, confirmed, in_progress, completed, cancelled)
├── scheduled_date
├── scheduled_time
├── notes
├── created_at
├── updated_at

booking_items
├── booking_id (FK)
├── product_id (FK)
├── quantity
├── reserved_until

booking_slots (untuk service)
├── id
├── service_id (FK)
├── date
├── time_slot
├── capacity
├── available_count
├── status

booking_reminders
├── id
├── booking_id (FK)
├── reminder_type (EMAIL, SMS, WHATSAPP)
├── scheduled_time
├── sent_at
```

### C. **Booking Workflow Integration with POS**

```
Customer Books Product A
↓
Booking Service: Reserve 2 units in inventory
(Inventory: Mark as "reserved", available = available - 2)
↓
Set reminder 1 hari sebelumnya
↓
Customer datang pada tanggal booked
↓
POS Kasir: Cari booking → auto-populate cart dengan booked items
↓
Process transaksi normal
↓
Booking status → completed
↓
Inventory: Release reserve, decrement stock
```

---

## 7. Deployment Architecture

### A. **Container Orchestration** (Kubernetes)
```yaml
namespaces:
  - pos-services
  - shared-infrastructure
  - monitoring

deployments:
  - pos-service-replica-3
  - inventory-service-replica-2
  - customer-service-replica-2
  - booking-service-replica-2
  - payment-service-replica-2
  - analytics-service-replica-1
  
statefulsets:
  - postgresql-cluster
  - redis-cluster
  - rabbitmq-cluster
```

### B. **CI/CD Pipeline**
```
Git Push → GitHub Actions
  ├── Unit Tests
  ├── Integration Tests
  ├── Build Docker Image
  ├── Push to Registry
  └── Deploy to Kubernetes (staging/production)
```

---

## 8. Security Considerations

1. **API Security:**
   - Rate limiting per endpoint
   - Input validation & sanitization
   - HTTPS/TLS everywhere

2. **Data Security:**
   - Encryption at rest (PostgreSQL)
   - Encryption in transit
   - PCI DSS compliance untuk payment

3. **Access Control:**
   - JWT tokens dengan expiration
   - Scoped API keys per service
   - Audit logging untuk sensitive operations

4. **Offline-First Security:**
   - Encrypt local storage (IndexedDB)
   - Validate transactions saat sync
   - Prevent duplicate submission

---

## 9. Monitoring & Observability

### A. **Logging** (ELK Stack / Loki)
```
- Application logs (structured JSON)
- API request/response logs
- Database query logs
- Error tracking (Sentry)
```

### B. **Metrics** (Prometheus + Grafana)
```
- Request latency
- Error rates
- Database connection pools
- Queue depths (RabbitMQ)
- Cache hit rates
```

### C. **Tracing** (Jaeger / Zipkin)
```
- Distributed tracing for cross-service calls
- Latency analysis
- Dependency mapping
```

---

## 10. Development Guidelines

### A. **Service Communication**
- **Synchronous:** gRPC atau REST HTTP/2 (for low-latency queries)
- **Asynchronous:** Message queues (RabbitMQ/Kafka) for events

### B. **Data Ownership**
- Each service owns its own database
- No direct database access between services
- API-first communication

### C. **Versioning**
```
/api/v1/pos/...    # Current stable
/api/v2/pos/...    # New features (parallel)
```

### D. **Testing Strategy**
- Unit tests (Jest, pytest)
- Integration tests (docker-compose)
- Contract tests (Pact)
- E2E tests (Cypress/Playwright)

---

## 11. Implementasi Roadmap

**Phase 1:** POS Service + Inventory Service + Payment Service
**Phase 2:** Customer/Loyalty Service + Promotions Engine
**Phase 3:** Booking Service
**Phase 4:** Analytics Service + Dashboard
**Phase 5:** Mobile Apps & Advanced Features

---

## 12. Technology Stack Summary

| Layer | Technology |
|-------|------------|
| **Frontend** | Vue.js/React, PWA, Service Worker, IndexedDB |
| **API Gateway** | Kong / Traefik |
| **POS Backend** | Node.js + Express atau Python + FastAPI |
| **Message Broker** | RabbitMQ / Kafka |
| **Database** | PostgreSQL, Redis |
| **Cache** | Redis |
| **Search** | Elasticsearch (optional) |
| **Auth** | Keycloak / Auth0 |
| **Container** | Docker |
| **Orchestration** | Kubernetes |
| **CI/CD** | GitHub Actions |
| **Monitoring** | Prometheus, Grafana, Loki, Sentry |
