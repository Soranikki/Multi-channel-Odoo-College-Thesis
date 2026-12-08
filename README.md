# Multi-Channel E-Commerce Integration Platform

<p align="center">
  <strong>A Multi-Channel E-Commerce Management System Built on Odoo 17</strong>
</p>

<p align="center">
  Integrating Shopee and TikTok Shop with a centralized ERP platform.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Odoo-17.0-714B67?style=for-the-badge&logo=odoo&logoColor=white" alt="Odoo 17"/>
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.11"/>
  <img src="https://img.shields.io/badge/FastAPI-Integration-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
</p>

---

## Overview

**Multi-Channel E-Commerce Integration Platform** is an ERP-based solution designed to centralize e-commerce operations across multiple online marketplaces.

The system integrates Shopee and TikTok Shop with Odoo 17 through an external integration middleware, allowing incoming orders and platform data to be processed through a unified business workflow.

Instead of managing each marketplace independently, businesses can use a centralized system to manage products, map external SKUs, process orders, monitor inventory, and analyze sales performance.

The project focuses on building a modular integration architecture that separates marketplace communication, data transformation, and ERP business logic.

## Key Features

### 1. Multi-Channel Integration
- Integration architecture for Shopee and TikTok Shop.
- Platform-specific adapters for handling different API payload structures.
- Webhook-based event ingestion.
- Standardized order payloads across marketplaces.
- Centralized channel configuration and synchronization monitoring.

### 2. Product & SKU Management
- Centralized internal product management.
- External SKU mapping for individual sales channels.
- Product identification and mapping resolution.
- Inventory synchronization workflows.
- Stock monitoring and adjustment management.

### 3. Order Management
- Centralized order processing from multiple channels.
- Raw order payload storage.
- Order parsing and normalization.
- Automated SKU mapping resolution.
- Order lifecycle management.
- Duplicate order protection and error tracking.

### 4. Inventory Management
- Centralized stock tracking.
- Stock reservation and deduction workflows.
- Inventory movement history.
- Manual stock adjustment.
- Low-stock monitoring.
- Overselling prevention.

### 5. Analytics & Reporting
- Multi-channel sales analytics.
- Revenue analysis by sales channel.
- Product sales performance.
- Order statistics and trends.
- Inventory monitoring.
- Data synchronization status monitoring.

### 6. Integration Monitoring
- Integration event tracking.
- Synchronization logs.
- Error handling and visibility.
- Middleware health checks.
- Raw and normalized event inspection.

## System Architecture

The system is divided into two main layers:

- **Odoo ERP Layer:** Handles business logic, operational data, inventory, order processing, and reporting.
- **Integration Services Layer:** Handles marketplace communication, webhook ingestion, data normalization, event persistence, and forwarding data to Odoo.

### Architecture Diagram

```mermaid
flowchart TB
    subgraph MARKETPLACES["E-Commerce Platforms"]
        SH["Shopee"]
        TT["TikTok Shop"]
    end

    subgraph INTEGRATION["Integration Services"]
        MS["Shopee Adapter"]
        MT["TikTok Adapter"]
        MW["FastAPI Middleware"]
        ES[("Integration PostgreSQL")]
        WS["Odoo WebSocket Connector"]
    end

    subgraph ERP["Odoo 17 ERP"]
        PI["Platform Integration"]
        CORE["Core Management"]
        PRODUCT["Product & Inventory"]
        ORDER["Sales Order Management"]
        REPORT["Analytics & Reporting"]
    end

    SH -->|"HTTP Webhook / REST"| MS
    TT -->|"HTTP Webhook / REST"| MT

    MS --> MW
    MT --> MW

    MW --> ES
    MW -->|"Internal WebSocket"| WS
    WS -->|"XML-RPC"| PI

    PI --> CORE
    CORE --> PRODUCT
    CORE --> ORDER
    PRODUCT --> ORDER
    ORDER --> REPORT
```

### Data Processing Workflow

1. Shopee or TikTok Shop sends order events to the integration middleware.
2. Platform adapters receive and interpret platform-specific payloads.
3. Middleware normalizes incoming data into a standardized order structure.
4. Integration events are persisted in a dedicated PostgreSQL database.
5. The internal connector forwards normalized events to Odoo.
6. Odoo stores incoming data as raw orders.
7. External SKUs are resolved against internal product mappings.
8. Valid orders enter the centralized order processing workflow.
9. Inventory and reporting modules consume the processed business data.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend development |
| Odoo 17 | ERP framework and business management |
| FastAPI | Integration middleware |
| PostgreSQL | ERP and integration data storage |
| Docker Compose | Integration service orchestration |
| WebSocket | Internal middleware-to-connector communication |
| XML-RPC | Odoo integration |
| JavaScript | Odoo frontend components |
| SCSS | Frontend styling |
| XML / QWeb | Odoo views and templates |

## Project Structure

```text
Multi-channel-Odoo-College-Thesis/
│
├── my_addons/
│   ├── mc_core/
│   │   ├── models/
│   │   ├── views/
│   │   ├── security/
│   │   └── data/
│   │
│   ├── mc_platform_integration/
│   │   ├── models/
│   │   ├── views/
│   │   └── data/
│   │
│   ├── mc_product_inventory/
│   │   ├── models/
│   │   ├── views/
│   │   ├── security/
│   │   └── data/
│   │
│   ├── mc_sale_order/
│   │   ├── models/
│   │   ├── views/
│   │   └── security/
│   │
│   ├── mc_dashboard/
│   │   ├── models/
│   │   ├── static/
│   │   └── views/
│   │
│   ├── mc_reporting/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── reports/
│   │   └── static/
│   │
│   └── multichannel_sync/
│       └── Legacy module
│
├── integration_services/
│   ├── middleware/
│   │   └── app/
│   │       ├── adapters/
│   │       │   ├── shopee_adapter.py
│   │       │   └── tiktok_adapter.py
│   │       ├── main.py
│   │       ├── normalizer.py
│   │       ├── resolver.py
│   │       └── event_store.py
│   │
│   ├── mock_shopee_api/
│   ├── mock_tiktok_api/
│   ├── odoo_ws_connector/
│   └── docker-compose.yml
│
├── docs/
├── odoo/
├── addons/
├── conf/
├── requirements.txt
└── README.md
```

## Odoo Custom Modules

| Module | Responsibility |
|---|---|
| `mc_core` | Core channel configuration, integration services, and synchronization logs |
| `mc_platform_integration` | Integration between Odoo and external middleware |
| `mc_product_inventory` | Product mapping and inventory management |
| `mc_sale_order` | Centralized multi-channel order management |
| `mc_dashboard` | Operational dashboard |
| `mc_reporting` | Sales analytics and reporting |
| `multichannel_sync` | Legacy module retained during module migration |

## Integration Services

The external integration layer consists of four main services:

| Service | Responsibility |
|---|---|
| Shopee Mock API | Simulates Shopee marketplace events |
| TikTok Mock API | Simulates TikTok Shop marketplace events |
| Middleware | Receives, normalizes, and persists integration events |
| Odoo WS Connector | Forwards normalized events to Odoo through XML-RPC |

The middleware also supports a dry-run mode, allowing integration workflows to be demonstrated without writing data into Odoo.

## Installation & Setup

### Prerequisites

- Python 3.11+
- PostgreSQL
- Docker Desktop
- Docker Compose
- Odoo 17 source code

### 1. Clone the Repository

```bash
git clone https://github.com/Soranikki/Multi-channel-Odoo-College-Thesis.git

cd Multi-channel-Odoo-College-Thesis
```

### 2. Configure Integration Services

```powershell
cd integration_services
Copy-Item .env.example .env
```

Configure the environment variables in `.env` according to your local environment.

Example configuration:

```env
ODOO_URL=http://host.docker.internal:8069
ODOO_DB=Multi-Channel
ODOO_USERNAME=your_username
ODOO_PASSWORD=your_password

DRY_RUN=true
```

Use `DRY_RUN=true` to test middleware without writing data into Odoo.

Set `DRY_RUN=false` when Odoo is running and the connector credentials have been configured.

### 3. Start Integration Services

```powershell
docker compose up --build
```

### 4. Configure Odoo

Configure Odoo to load the custom addons directory:

```ini
[options]
addons_path = addons,my_addons
```

Make sure PostgreSQL and Odoo are configured and running.

Install the custom modules through the Odoo Apps interface, following their dependencies.

### 5. Verify Integration Services

Check the health endpoints:

```powershell
curl.exe http://localhost:8011/health
curl.exe http://localhost:8012/health
curl.exe http://localhost:8020/health
curl.exe http://localhost:8030/health
```

## Testing & Demo

The repository includes mock marketplace APIs to demonstrate the integration workflow without requiring live marketplace credentials.

Inspect incoming raw events:

```powershell
curl.exe http://localhost:8020/raw-events
```

Inspect normalized events:

```powershell
curl.exe http://localhost:8020/normalized-events
```

Inspect pending events:

```powershell
curl.exe http://localhost:8020/api/events/pending
```

Trigger mock order backfill:

```powershell
curl.exe -X POST "http://localhost:8020/api/backfill/shopee?limit=10"
curl.exe -X POST "http://localhost:8020/api/backfill/tiktok?limit=10"
```

## Future Improvements

- Integrate additional e-commerce marketplaces.
- Improve real-time inventory synchronization.
- Expand automated reconciliation and retry mechanisms.
- Enhance analytics and business intelligence capabilities.
- Improve integration observability and monitoring.
- Add more comprehensive automated integration tests.

## Project Information

**Project:** Multi-Channel E-Commerce Integration Platform

**Framework:** Odoo 17

**Project Type:** College Graduation Thesis

**Repository:** [GitHub - Multi-channel-Odoo-College-Thesis](https://github.com/Soranikki/Multi-channel-Odoo-College-Thesis)

---

<p align="center">
  <strong>Built with Python, Odoo 17, FastAPI, and PostgreSQL.</strong>
</p>
