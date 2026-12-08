# Multi-Channel E-Commerce Integration Platform

<p align="center">
  <strong>A Multi-Channel E-Commerce Management System Built on Odoo 17</strong>
</p>

<p align="center">
  Integrating Shopee and TikTok Shop workflows with a centralized ERP platform.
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

**Multi-Channel E-Commerce Integration Platform** is a college thesis project that extends Odoo 17 with a modular workflow for managing orders, product mappings, inventory synchronization, and reporting across multiple sales channels.

The integration layer is implemented as a separate FastAPI middleware and Odoo WebSocket Connector. The repository currently includes **Shopee and TikTok Shop mock services** for demonstrating the integration flow; the default channel configurations point to these local mock APIs. This project should therefore be understood as an integration prototype/simulation, not as a verified production connection to the live Shopee or TikTok Shop APIs.

The architecture separates marketplace-facing HTTP communication and payload normalization from Odoo's ERP business logic.

## Key Features

### Multi-channel order ingestion
- HTTP webhook endpoints for channel events.
- Configurable field mappings to normalize different marketplace payload formats.
- HMAC-SHA256 webhook signature verification, configurable through environment variables.
- Raw and normalized event inspection.
- PostgreSQL-backed integration event records with delivery status and error information.
- Internal WebSocket delivery from middleware to the Odoo connector.
- ACK/NACK handling and pending-event draining when the connector reconnects.

### Product and channel mapping
- Map an external marketplace SKU to an Odoo product for a specific channel.
- Enforce unique external SKU mappings per channel.
- Calculate a channel sync quantity from forecasted availability minus a configurable buffer.

### Order processing in Odoo
- Store incoming marketplace data as raw orders.
- Parse normalized order data and validate required fields.
- Resolve order lines through channel-specific product mappings.
- Create or update Odoo Sales Orders.
- Check available-to-sync quantity when strict stock checking is enabled.
- Track processing state, errors, and synchronization logs.
- Reconcile marketplace order/payment statuses with the related Sales Order where supported.

### Outbound inventory synchronization
- Queue stock quantity changes in Odoo.
- Let the connector claim pending stock-sync records through XML-RPC.
- Send inventory updates to the middleware over HTTP.
- Let middleware dispatch configured PUT/POST requests to the channel inventory endpoint.
- Record successful and failed queue attempts in Odoo.

### Dashboard and reporting
- Odoo backend dashboard for multi-channel operational metrics.
- Reporting views for sales, channel performance, products, inventory, and synchronization status.
- QWeb report templates and frontend assets.

## System Architecture

The application is split into three logical parts:

1. **Marketplace simulators** generate sample Shopee and TikTok Shop events and expose mock order/inventory endpoints.
2. **Integration services** verify incoming webhooks, persist and normalize events, and communicate with the Odoo connector.
3. **Odoo 17** owns channel configuration, product mappings, raw orders, Sales Orders, stock-sync queues, logs, dashboard, and reports.

### Architecture diagram

~~~mermaid
flowchart TB
    subgraph SIM["Marketplace simulators in this repository"]
        SH["Mock Shopee API"]
        TT["Mock TikTok Shop API"]
    end

    subgraph INT["Integration services"]
        MW["FastAPI Middleware<br/>Webhook + HMAC verification"]
        RAW["Raw event JSONL store"]
        NORM["Config-driven payload normalizer"]
        DB[("Integration PostgreSQL<br/>integration_events")]
        WS["Internal WebSocket<br/>/ws/odoo"]
        CON["Odoo WS Connector<br/>Event consumer + pending drain"]
        POLL["Outbound stock poller"]
    end

    subgraph ERP["Odoo 17 ERP"]
        CH["mc.channel"]
        RO["mc.raw.order"]
        MAP["mc.product.mapping"]
        SO["sale.order"]
        QUEUE["mc.stock.sync.queue"]
        LOG["mc.sync.log"]
        UI["Dashboard and Reports"]
    end

    SH -->|"Signed HTTP webhook"| MW
    TT -->|"Signed HTTP webhook"| MW
    MW --> RAW
    MW --> NORM
    NORM --> DB
    NORM --> WS
    WS <-->|"Normalized events / ACK / NACK"| CON
    CON -->|"XML-RPC: ingest_normalized_order"| CH
    CH --> RO
    RO --> MAP
    RO --> SO
    CH --> LOG
    SO --> UI
    MAP --> QUEUE
    QUEUE -->|"XML-RPC polling / claim"| POLL
    POLL -->|"HTTP POST inventory payload"| MW
    MW -->|"Configured HTTP PUT/POST"| SH
    MW -->|"Configured HTTP PUT/POST"| TT
~~~

The diagram shows the implemented logical paths. The marketplace endpoints in the default configuration are the repository's mock services.

### Incoming order workflow

1. A mock marketplace sends a signed HTTP webhook to the middleware endpoint for its channel.
2. Middleware verifies the HMAC signature when webhook verification is enabled.
3. The raw event is appended to the raw-event JSONL store.
4. The normalizer uses the channel's configured field paths to produce a common order payload.
5. The normalized event is appended to the normalized-event JSONL store and queued in the integration PostgreSQL database.
6. Middleware broadcasts the normalized event to connected Odoo connectors over WebSocket.
7. The connector calls Odoo's XML-RPC method, **mc.channel.ingest_normalized_order**.
8. Odoo creates or updates the channel's raw order, parses it, checks product mappings, processes eligible orders into Sales Orders, and reconciles channel statuses.
9. The connector returns ACK or NACK. Middleware updates the event delivery status; pending events can also be drained over HTTP after a connector reconnects.

### Outbound inventory workflow

1. Odoo's product mapping logic calculates the quantity to publish for each active channel mapping.
2. Changed quantities are added to **mc.stock.sync.queue**.
3. The connector polls Odoo for pending stock-sync records through XML-RPC.
4. The connector posts the platform, external SKU, and quantity to middleware's **/api/outbound/inventory** endpoint.
5. Middleware reads the channel's configured inventory endpoint and sends the configured HTTP PUT or POST request.
6. The connector marks the queue record done after middleware accepts the dispatch, or records a failure for retry.

**Important:** the connector-to-middleware request and middleware-to-marketplace response are separate steps. A queue item marked done means the middleware successfully dispatched the configured request and received a successful HTTP response; it is not a general guarantee of marketplace-side business reconciliation.

## Odoo Module Dependencies

The arrows below mean **“depends on”**, following the Odoo manifests.

~~~mermaid
flowchart TD
    CORE["mc_core"]
    PRODUCT["mc_product_inventory"]
    SALE["mc_sale_order"]
    PLATFORM["mc_platform_integration"]
    DASH["mc_dashboard"]
    REPORT["mc_reporting"]

    PRODUCT --> CORE
    SALE --> PRODUCT
    PLATFORM --> SALE
    DASH --> SALE
    DASH --> PRODUCT
    REPORT --> PLATFORM
    REPORT --> SALE
    REPORT --> PRODUCT
~~~

| Module | Responsibility | Main dependencies |
|---|---|---|
| **mc_core** | Shared channel configuration, integration service configuration, security, menus, and synchronization logs | Odoo base, mail |
| **mc_product_inventory** | Channel-specific product/SKU mapping and stock synchronization queue | mc_core, stock |
| **mc_sale_order** | Raw marketplace orders and their processing into Odoo Sales Orders | mc_product_inventory, sale_stock |
| **mc_platform_integration** | Middleware integration entry point, channel lifecycle integration, and scheduled order processing/reconciliation | mc_sale_order |
| **mc_dashboard** | Multi-channel operational dashboard | mc_sale_order, mc_product_inventory, board, web |
| **mc_reporting** | Multi-channel reporting and report exports | mc_sale_order, mc_product_inventory, mc_platform_integration, web |
| **multichannel_sync** | Legacy module retained during the migration to the modular addons | Legacy module |

## Technology Stack

| Technology | Role |
|---|---|
| Python | Backend and integration service implementation |
| Odoo 17 | ERP framework and business workflows |
| FastAPI | HTTP middleware and connector service endpoints |
| PostgreSQL | Odoo database and separate integration-event database |
| Docker Compose | Local integration-service orchestration |
| WebSocket | Internal middleware-to-connector event delivery |
| XML-RPC | Connector-to-Odoo model calls |
| HTTP / REST | Webhooks and middleware-to-channel inventory requests |
| JavaScript / OWL assets | Odoo backend dashboard and reporting UI |
| XML / QWeb / SCSS | Odoo views, report templates, and styling |

## Project Structure

~~~text
Multi-channel-Odoo-College-Thesis/
├── my_addons/
│   ├── mc_core/
│   ├── mc_platform_integration/
│   ├── mc_product_inventory/
│   ├── mc_sale_order/
│   ├── mc_dashboard/
│   ├── mc_reporting/
│   └── multichannel_sync/       # Legacy module
├── integration_services/
│   ├── middleware/
│   │   └── app/
│   │       ├── data/
│   │       ├── main.py
│   │       ├── normalizer.py
│   │       ├── resolver.py
│   │       ├── event_store.py
│   │       └── raw_store.py
│   ├── mock_shopee_api/
│   ├── mock_tiktok_api/
│   ├── odoo_ws_connector/
│   │   ├── main.py
│   │   └── odoo_client.py
│   └── docker-compose.yml
├── docs/
├── odoo/                        # Odoo source tree
├── addons/                      # Odoo addons
├── conf/
├── requirements.txt
└── README.md
~~~

## Integration Services

| Service | Default port | Responsibility |
|---|---:|---|
| Mock Shopee API | 8011 | Simulates Shopee order events and inventory endpoints |
| Mock TikTok Shop API | 8012 | Simulates TikTok Shop order events and inventory endpoints |
| FastAPI Middleware | 8020 | Webhook ingestion, signature verification, normalization, event persistence, channel configuration, outbound inventory dispatch |
| Odoo WS Connector | 8030 | WebSocket event consumer, pending-event drain, XML-RPC calls to Odoo, outbound stock polling |

The integration event database runs as a separate PostgreSQL container and is exposed on host port **5433** by the Compose file. Odoo continues to use its own configured PostgreSQL database.

## Installation & Setup

### Prerequisites

- Windows with PowerShell (or another supported shell)
- Docker Desktop with Docker Compose
- Python 3.11+ for the Python services
- Odoo 17 source code and a configured Odoo PostgreSQL database for full integration

### 1. Clone the repository

~~~powershell
git clone https://github.com/Soranikki/Multi-channel-Odoo-College-Thesis.git
cd Multi-channel-Odoo-College-Thesis
~~~

### 2. Configure integration services

The Compose file supplies development defaults, so a local **.env** file is optional. To override them, create **integration_services/.env** and set the values for your environment.

Example:

~~~env
DRY_RUN=true
ODOO_URL=http://host.docker.internal:8069
ODOO_DB=Multi-Channel
ODOO_USERNAME=admin
ODOO_PASSWORD=your_odoo_password
WEBHOOK_SECRET=replace-with-a-local-development-secret
~~~

Keep **DRY_RUN=true** while testing middleware and the connector without writing orders into Odoo. Set **DRY_RUN=false** only after Odoo is running, the custom modules are installed, channel integration is enabled, and the connector credentials are correct.

Do not commit real credentials or production secrets.

### 3. Start integration services

~~~powershell
cd integration_services
docker compose up --build
~~~

### 4. Configure Odoo

Configure Odoo to include the repository's custom addons directory in its addons path. For example, if Odoo is launched from the repository root:

~~~ini
[options]
addons_path = addons,my_addons
~~~

Adjust the paths to match the location of your Odoo configuration and source tree. Start Odoo, update the Apps list, and install the custom modules in dependency order (or let Odoo resolve their declared dependencies).

For live connector ingestion in the local simulation, make sure the relevant Odoo channel records exist and **Realtime Integration Enabled** is enabled.

### 5. Verify the services

~~~powershell
curl.exe http://localhost:8011/health
curl.exe http://localhost:8012/health
curl.exe http://localhost:8020/health
curl.exe http://localhost:8030/health
~~~

## Testing & Demo

The mock services allow the event flow to be demonstrated without marketplace credentials.

Inspect events received by middleware:

~~~powershell
curl.exe "http://localhost:8020/raw-events"
curl.exe "http://localhost:8020/normalized-events"
~~~

Inspect integration events and pending deliveries:

~~~powershell
curl.exe "http://localhost:8020/api/events"
curl.exe "http://localhost:8020/api/events/pending"
~~~

Trigger order backfill from the configured mock endpoints:

~~~powershell
curl.exe -X POST "http://localhost:8020/api/backfill/shopee?limit=10"
curl.exe -X POST "http://localhost:8020/api/backfill/tiktok?limit=10"
~~~

The middleware API also exposes interactive API documentation at **http://localhost:8020/docs** when the service is running.

## Current Scope & Limitations

- Shopee and TikTok Shop are represented by local mock APIs in the default Docker Compose setup. Live marketplace API credentials, authorization flows, and production endpoint compatibility are not established by this repository's default configuration.
- The integration middleware and Odoo connector are designed as separate services; actual Odoo writes require a reachable Odoo instance, installed custom modules, valid credentials, and **DRY_RUN=false**.
- The README describes the implemented integration workflow and local simulation. It does not claim production-grade marketplace certification or guaranteed delivery semantics.

## Future Improvements

- Implement and validate live marketplace API adapters and authorization flows.
- Expand automated tests for webhook verification, duplicate/replayed events, connector reconnection, and outbound inventory failures.
- Strengthen event retry, delivery observability, and operational monitoring.
- Add broader reconciliation and integration scenarios.
- Extend support to additional marketplaces.

## Project Information

- **Project:** Multi-Channel E-Commerce Integration Platform
- **Framework:** Odoo 17
- **Project type:** College Graduation Thesis
- **Repository:** [GitHub - Multi-channel-Odoo-College-Thesis](https://github.com/Soranikki/Multi-channel-Odoo-College-Thesis)

---

<p align="center">
  <strong>Built with Python, Odoo 17, FastAPI, and PostgreSQL.</strong>
</p>
