# Observa

**Observa** is a modern, extensible database studio built for developers who want a fast and unified way to explore, query, and understand their data.

It provides a clean web interface for interacting with multiple database systems through a single consistent experience. Observa is designed with a modular architecture that allows it to support multiple databases while keeping the core engine simple, performant, and extensible.

The backend is written in Go, while the frontend is powered by Vite and TanStack to provide a responsive developer experience similar to modern developer tools.

Observa aims to become a lightweight and extensible database exploration and observability platform.

---

## Features

- Multi-database support
- Query execution with real-time results
- Schema and table explorer
- Interactive data viewer
- Large dataset support with virtualized tables
- Extensible adapter-based database architecture
- Clean web UI designed for developers

---

## Supported Databases

Observa currently supports:

- PostgreSQL
- MySQL
- SQLite

The architecture is designed to easily add support for additional databases in the future.

---

## Architecture

Observa follows a modular architecture that separates the core engine from database implementations and HTTP frameworks.

```
observa
│
├── cmd/
│   └── observa
│
├── internal/
│
│   ├── adapter/
│   │   ├── mysql
│   │   ├── postgres
│   │   └── sqlite
│
│   ├── engine/
│   │   ├── query
│   │   ├── schema
│   │   └── connection
│
│   ├── transport/
│   │   ├── echo
│   │   ├── gin
│   │   └── chi
│
│   └── websocket/
│
└── web/
    └── observa-ui
```

### Key Concepts

**Database Adapter Layer**

Each database is implemented as an adapter that conforms to a common interface. This allows Observa to interact with different database systems without changing the core engine.

**Transport Layer**

Observa separates the HTTP layer from the application logic, allowing the project to support multiple Go web frameworks such as:

- Echo
- Gin
- Chi

**Frontend**

The UI is built with modern frontend tools including:

- Vite
- TanStack Query
- TanStack Table

---

## Getting Started

### Requirements

- Go 1.22+
- Node.js 18+

---

### Clone the repository

```bash
git clone https://github.com/yourusername/observa.git
cd observa
```

---

### Run the backend

```bash
go run ./cmd/observa
```

---

### Run the frontend

```bash
cd web/observa-ui
npm install
npm run dev
```

---

## Example Use Cases

Observa can be used for:

- Exploring database schemas
- Running and testing SQL queries
- Inspecting table data
- Understanding relationships between tables
- Debugging database behavior

---

## Roadmap

Planned features include:

- Query history and saved queries
- Query execution plans
- Database performance insights
- Schema visualization
- Connection management
- Plugin system for new database types

Future database support may include:

- MongoDB
- Redis
- ClickHouse
- ElasticSearch

---

## Design Goals

Observa is built around a few core principles:

- **Database agnostic** architecture
- **Extensibility through adapters**
- **High performance query handling**
- **Developer-focused experience**
- **Modern web interface**
