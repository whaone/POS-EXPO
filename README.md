# POS EXPO - Point of Sale Microservices Platform

## 🎯 Project Overview

POS EXPO adalah platform Point of Sale (POS) berbasis microservices yang dirancang untuk retail modern dengan fitur offline-first, multi-cabang, dan terintegrasi penuh dengan sistem booking, loyalty, dan analytics.

## 🚀 Key Features

### Core POS Features
- ✅ **Real-time Transaction Processing** - Pemrosesan transaksi cepat dengan UI responsif
- ✅ **Offline-First Architecture** - Tetap beroperasi saat internet terputus, auto-sync saat kembali online
- ✅ **Multi-Payment Methods** - Tunai, QRIS, Kartu Kredit, dengan support split payment
- ✅ **Cash Control System** - Buka/tutup kas dengan audit trail lengkap untuk deteksi fraud
- ✅ **Transaction Parking** - Tahan transaksi pelanggan sementara untuk melayani pelanggan lain
- ✅ **Barcode Scanning** - Scan produk otomatis dengan pencarian cepat

### Customer & Loyalty Management
- ✅ **Customer Profiling** - Database pelanggan dengan riwayat transaksi
- ✅ **Loyalty Points System** - Otomasi poin belanja & reward redemption
- ✅ **Tiered Pricing** - Harga berbeda per tipe customer (Retail, Grosir, VIP)
- ✅ **Customer CRM** - Segmentasi & personalisasi customer

### Promotions & Smart Discounts
- ✅ **Conditional Discounts** - "Beli 2 Gratis 1", "Minimal Pembelian", dll
- ✅ **Automated Price Markdown** - Happy hour pricing, expired date markdown
- ✅ **Promotion Rules Engine** - Flexible rules configuration

### Multi-Shop & Inventory
- ✅ **Multi-Branch Management** - 1 system untuk banyak cabang toko
- ✅ **Real-time Stock Checking** - Cek stok antar gudang dari POS
- ✅ **Inventory Sync** - Sinkronisasi stok real-time

### Booking System ⭐
- ✅ **Product Pre-order** - Reservasi produk dari POS
- ✅ **Service Slot Booking** - Booking slot untuk layanan (potong rambut, cuci, dll)
- ✅ **Delivery Booking** - Jadwal pengiriman barang
- ✅ **Automated Reminders** - Email, SMS, WhatsApp reminders

### Analytics & Reporting
- ✅ **Sales Analytics** - Real-time dashboard penjualan
- ✅ **Product Performance** - Fast moving vs slow moving products
- ✅ **Salesperson Analytics** - Performa kasir & staff
- ✅ **Customizable Reports** - Export PDF/Excel

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│           API Gateway (Kong/Traefik)               │
│     Authentication, Rate Limiting, Routing          │
└─────────────────────────────────────────────────────┘
                       ↓
┌────────┬────────┬────────┬────────┬────────┐
│  POS   │Inventory│Customer│Booking │Payment │
│Service │Service  │Service │Service │Service │
└────────┴────────┴────────┴────────┴────────┘
         ↓ Events / Async Communication
┌─────────────────────────────────────────┐
│  Message Broker (RabbitMQ / Kafka)     │
└─────────────────────────────────────────┘
         ↓
┌────────┬────────┬────────┐
│PostgreSQL│Redis  │Elasticsearch│
│Database │Cache  │(Optional)   │
└────────┴────────┴────────┘
```

### Microservices

1. **POS Service** - Transaksi penjualan, cash control, parkir transaksi
2. **Inventory Service** - Manajemen stok, warehouse, transfer antar gudang
3. **Customer Service** - CRM, loyalty points, customer segmentation
4. **Booking Service** - Reservasi produk, service slots, delivery scheduling
5. **Payment Service** - Proses pembayaran, split payment, reconciliation
6. **Promotion Service** - Rules engine, discount calculation
7. **Analytics Service** - Dashboard, reports, business intelligence
8. **Notification Service** - Email, SMS, Push notifications

---

## 📁 Project Structure

```
POS-EXPO/
├── docs/
│   ├── ARCHITECTURE.md          # Dokumentasi arsitektur lengkap
│   ├── API_SPECIFICATION.md     # Spesifikasi API endpoints
│   ├── DATABASE_SCHEMA.md       # Database schema design
│   └── DEPLOYMENT.md            # Deployment guide
│
├── services/
│   ├── pos-service/             # POS Core Service
│   ├── inventory-service/       # Inventory Management
│   ├── customer-service/        # Customer & Loyalty
│   ├── booking-service/         # Booking System
│   ├── payment-service/         # Payment Processing
│   ├── promotion-service/       # Promotions Engine
│   ├── analytics-service/       # Analytics & Dashboard
│   └── notification-service/    # Notifications
│
├── frontend/
│   ├── pos-frontend/            # POS UI (Vue.js/React)
│   ├── admin-dashboard/         # Admin Dashboard
│   └── mobile-app/              # Mobile App (React Native)
│
├── shared/
│   ├── common-lib/              # Shared libraries
│   ├── message-queue/           # Message queue configs
│   └── auth-service/            # Authentication
│
├── infrastructure/
│   ├── docker-compose.yml       # Development environment
│   ├── kubernetes/              # K8s manifests
│   └── terraform/               # Infrastructure as Code
│
├── scripts/
│   ├── setup.sh                 # Setup script
│   └── migrate-db.sh            # Database migration
│
└── README.md                    # This file
```

---

## 🛠️ Tech Stack

### Backend
- **Runtime:** Node.js 18+ / Python 3.10+
- **Framework:** Express.js / FastAPI
- **Database:** PostgreSQL 14+, Redis 7+
- **Message Queue:** RabbitMQ / Apache Kafka
- **API:** REST + gRPC

### Frontend
- **Web:** Vue.js 3 / React 18
- **PWA:** Service Workers, IndexedDB, PouchDB
- **Mobile:** React Native / Flutter
- **UI Framework:** Tailwind CSS, Vuetify, Material-UI

### DevOps
- **Containerization:** Docker
- **Orchestration:** Kubernetes
- **CI/CD:** GitHub Actions
- **Monitoring:** Prometheus, Grafana, ELK Stack
- **IaC:** Terraform, Helm

---

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- Node.js 18+ (optional, untuk development)
- Git

### Development Setup

```bash
# Clone repository
git clone https://github.com/whaone/POS-EXPO.git
cd POS-EXPO

# Setup environment
cp .env.example .env

# Start services with Docker Compose
docker-compose -f docker-compose.yml up -d

# Initialize databases
bash scripts/migrate-db.sh

# Access services
# POS Frontend: http://localhost:3000
# Admin Dashboard: http://localhost:3001
# API Docs: http://localhost:8080/swagger
```

### Manual Setup (Development)

```bash
# Install dependencies for a service
cd services/pos-service
npm install

# Setup environment
cp .env.example .env

# Run database migrations
npm run migrate

# Start development server
npm run dev
```

---

## 📚 Documentation

- **[Architecture Guide](docs/ARCHITECTURE.md)** - Detailed system architecture
- **[API Specification](docs/API_SPECIFICATION.md)** - Complete API endpoints
- **[Database Schema](docs/DATABASE_SCHEMA.md)** - Database design
- **[Deployment Guide](docs/DEPLOYMENT.md)** - Production deployment
- **[Contributing](CONTRIBUTING.md)** - How to contribute

---

## 🔄 Implementation Roadmap

### Phase 1: Core Infrastructure ✅
- [ ] API Gateway setup
- [ ] Authentication service
- [ ] Database infrastructure
- [ ] Message broker setup

### Phase 2: Core Services (Months 1-3)
- [ ] POS Service (transactions, cash control)
- [ ] Inventory Service (stock management)
- [ ] Payment Service (payment processing)
- [ ] POS Frontend (UI/UX)

### Phase 3: Advanced Features (Months 4-6)
- [ ] Customer Service & Loyalty
- [ ] Promotion Engine
- [ ] Booking Service
- [ ] Admin Dashboard

### Phase 4: Analytics & Intelligence (Months 7-9)
- [ ] Analytics Service
- [ ] Real-time Dashboard
- [ ] Business Intelligence
- [ ] Advanced Reporting

### Phase 5: Mobile & Scale (Months 10-12)
- [ ] Mobile POS App
- [ ] Mobile Admin App
- [ ] Performance optimization
- [ ] Multi-language support
- [ ] Security hardening

---

## 🔐 Security

- ✅ JWT-based authentication
- ✅ Role-based access control (RBAC)
- ✅ Encryption at rest & in transit (TLS)
- ✅ Input validation & sanitization
- ✅ Rate limiting & DDoS protection
- ✅ PCI DSS compliance for payments
- ✅ Audit logging for sensitive operations
- ✅ Encrypted offline storage (IndexedDB)

---

## 📊 Monitoring & Observability

- **Logging:** ELK Stack (Elasticsearch, Logstash, Kibana) / Loki
- **Metrics:** Prometheus + Grafana
- **Tracing:** Jaeger / Zipkin
- **Error Tracking:** Sentry
- **Health Checks:** Kubernetes liveness & readiness probes

---

## 🤝 Contributing

Kami menerima kontribusi dari komunitas! Silakan:

1. Fork repository ini
2. Buat feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push ke branch (`git push origin feature/AmazingFeature`)
5. Buka Pull Request

Lihat [CONTRIBUTING.md](CONTRIBUTING.md) untuk detail lebih lanjut.

---

## 📝 License

Project ini dilisensikan di bawah MIT License - lihat file [LICENSE](LICENSE) untuk detail.

---

## 📞 Support

- 📧 Email: support@pos-expo.io
- 💬 Discord: [Join our community](https://discord.gg/pos-expo)
- 📖 Documentation: [docs.pos-expo.io](https://docs.pos-expo.io)
- 🐛 Issues: [GitHub Issues](https://github.com/whaone/POS-EXPO/issues)

---

## 🙏 Acknowledgments

Terimakasih kepada:
- Komunitas open-source untuk libraries dan tools yang luar biasa
- Contributors dan testers
- Inspirasi dari Odoo, Square, Toast, dan platform POS modern lainnya

---

**POS EXPO - Transforming Retail with Modern Technology** 🚀
