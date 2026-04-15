# Changelog

All notable changes to BADWOLF PostgreSQL Manager will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-04-12

### 🚀 Initial Release

#### 🖥️ Core Platform
- **Tauri v2 + React 19 + Rust** desktop application — no Electron, native performance
- **PostgreSQL wire protocol** via Rust `postgres` crate with `Mutex<Client>` state management
- **120+ React components** across 141,000+ lines of TypeScript
- **6 cyberpunk themes** — Neon Cyber, Blood Circuit, Matrix, Synthwave, Amber Terminal, Ice
- **Command Palette** with 104 commands (⌘K) — instant access to every feature
- **Ribbon Toolbar** with categorized feature groups for visual navigation
- **Keyboard Shortcuts Overlay** — discoverable hotkeys for power users
- **Achievements & Gamification System** — unlock badges as you master features
- **CodeMirror 6 SQL Editor** — syntax highlighting, autocomplete, one-dark theme
- **Recharts Data Visualization** — charts, sparklines, and dashboards
- **Virtualized Lists** via @tanstack/react-virtual for large dataset scrolling

#### 🗄️ Database Management (8 features)
- **🔌 Connection Builder** — 5-tab Navicat-quality connection dialog with host/port/dbname/user/password fields, SSL options, and connection string parsing
- **🔐 Saved Connections Vault** — encrypted connection storage with environment labels (Production, Staging, Dev) and quick-connect
- **🗄️ Multi-Database Workspace** — seamless connection switching with saved state per database, tabbed workspace
- **🎨 Connection-Aware Theming** — automatic theme changes based on environment detection (red for production, green for dev) with visual cues
- **💾 pg_dump / pg_restore** — command generator for backup and restore operations with SQL export fallback for environments without pg_dump
- **📥 Data Import Wizard** — 6-step guided CSV/JSON/SQL import with column mapping, type detection, and preview
- **🔒 SSH Tunnel Manager** — tunnel profiles with key-based and password authentication, port forwarding configuration
- **🔎 Cross-Database Search** — search for values across all tables and schemas in connected databases

#### 🔍 Query & SQL Tools (10 features)
- **🏗️ Query Builder** — visual drag-and-drop query construction with JOIN support, WHERE clause builder, and SQL preview
- **👁️ View Builder** — GUI for creating and editing PostgreSQL views with live SQL generation
- **📝 Saved Queries** — save, organize, and recall frequently used SQL queries
- **📜 Query History** — full history of executed queries with timestamps, duration, and re-execute capability
- **✂️ Query Snippets** — reusable SQL snippet library with variable substitution
- **📝 Parameterized Templates** — SQL templates with named parameters and type-safe variable binding
- **💻 SQL REPL** — interactive SQL console with multi-statement execution and result streaming
- **💻 psql Terminal** — embedded psql-like terminal experience within the app
- **✏️ Inline Data Editor** — edit cell values directly in query results with type-aware input controls
- **🤖 AI Query Copilot** — AI-powered SQL generation from natural language descriptions

#### 📊 Monitoring & Performance (8 features)
- **💓 Health Monitor** — real-time PostgreSQL server health dashboard with key metrics
- **💯 Database Health Score** — composite health score calculated from connections, bloat, cache hit ratio, and replication lag
- **📊 Live Performance HUD** — heads-up display overlay showing TPS, active connections, cache ratio, and buffer usage in real time
- **🔥 Query Flame Graph** — flame graph visualization of query execution showing time spent in each operation node
- **📋 Health Report Generator** — one-click comprehensive health assessment exported as detailed report
- **🐘 Query Stats (pg_stat_statements)** — deep analysis of query performance statistics, top queries by time/calls/rows
- **🐘 Statistics Collector Dashboard** — visual dashboard for PostgreSQL's internal statistics collector data
- **⏺️ Activity Recorder** — record and replay database activity sessions for debugging and auditing

#### 🏛️ Schema & Design (10 features)
- **📐 ER Diagram** — auto-generated entity-relationship diagrams from live schema with foreign key visualization
- **🔀 Schema Diff** — side-by-side comparison of schema objects between databases or snapshots
- **⚖️ Schema Compare & Sync** — compare schemas across databases and generate sync migration SQL
- **🕰️ Schema Version Control** — Git-like version tracking for schema changes with diff, commit, and rollback
- **📅 Schema Change Timeline** — chronological visualization of all DDL changes over time
- **🔄 Migration Tracker** — track and manage schema migrations with up/down SQL and execution status
- **🗺️ 3D Schema Visualization** — interactive 3D rendering of database schema relationships
- **📊 Column Statistics** — detailed per-column statistics including distribution, null ratio, and most common values
- **🏗️ Constraint Builder** — visual interface for building CHECK, UNIQUE, EXCLUDE, and foreign key constraints
- **📖 Auto Documentation** — automatically generate comprehensive documentation for schemas, tables, and functions

#### 🛡️ Security & Access Control (5 features)
- **👥 Roles & Permissions Manager** — full role hierarchy management with GRANT/REVOKE visualization
- **🔐 Row-Level Security (RLS) Manager** — create, edit, and test RLS policies with policy simulation
- **🎭 Data Masking** — define masking rules for sensitive columns (email, SSN, credit card) with preview
- **📋 Audit Log Viewer** — browse and search audit trail entries with filtering by user, action, and timestamp
- **🔒 Advisory Lock Monitor** — inspect and manage PostgreSQL advisory locks across sessions

#### 🔄 Replication & High Availability (4 features)
- **📡 Replication Monitor** — real-time replication lag tracking with primary/standby status visualization
- **📢 Pub/Sub Manager** — manage PostgreSQL logical replication publications and subscriptions
- **📬 LISTEN / NOTIFY Console** — interactive console for PostgreSQL's LISTEN/NOTIFY messaging system
- **🔍 WAL Inspector** — inspect Write-Ahead Log segments, LSN positions, and WAL generation rate

#### ⚙️ Automation & Extensions (7 features)
- **⏰ Scheduled Jobs (pg_cron)** — create and manage pg_cron scheduled jobs with cron expression builder
- **🧩 Extension Marketplace** — browse, install, and manage PostgreSQL extensions with one-click setup
- **🔌 Plugin System** — extensible plugin architecture for adding custom features and integrations
- **🌐 Foreign Data Wrappers (FDW) Studio** — configure and manage foreign data wrappers and foreign tables
- **🎯 Event Trigger Manager** — create and manage DDL event triggers with function binding
- **🔧 Custom Type Manager** — create and manage composite types, enums, domains, and range types
- **📋 Sequence Manager** — view and manage all sequences with current value, increment, and ownership info

#### 🧪 Data Tools & Analysis (10 features)
- **✅ Data Validation** — define and run validation rules against table data with pass/fail reporting
- **🔗 FK Navigator** — visually navigate foreign key relationships, drill into related records
- **🎲 Data Generator** — generate realistic test data with configurable column generators and row counts
- **🔀 Data Diff** — compare data between two tables or queries with row-level diff highlighting
- **🔄 Column Transform** — batch transform column values with built-in functions (trim, upper, regex replace)
- **⏪ Time Travel** — browse historical table data using PostgreSQL's MVCC snapshots
- **📈 Cell Sparklines** — inline sparkline charts in query result cells for numeric columns
- **🗺️ Data Lineage** — trace data flow and dependencies across tables, views, and functions
- **📦 Data Pipeline** — visual pipeline builder for ETL workflows with transform and load steps
- **📊 Data Storytelling** — build narrative data presentations combining queries, charts, and annotations

#### 🧠 AI & Intelligence (5 features)
- **🤖 AI Assistant** — conversational AI for database questions, query help, and optimization advice
- **💡 Smart Query Suggestions** — context-aware SQL suggestions based on schema and query patterns
- **🔎 Query Performance Advisor** — automated analysis of slow queries with actionable optimization recommendations
- **📊 Natural Language Dashboard** — generate dashboards from plain English descriptions
- **🚨 Anomaly Detector** — detect unusual patterns in query performance, data growth, and connection activity

#### 🧰 DBA Power Tools (10 features)
- **🔬 Query Profiler** — detailed query execution profiling with plan analysis and I/O statistics
- **🌳 Explain Tree** — visual EXPLAIN ANALYZE tree with node-level cost, rows, and timing
- **🔍 Query Explain Visualizer** — enhanced visual representation of query execution plans
- **📊 Query Plan Diff** — compare two query execution plans side-by-side to evaluate optimization impact
- **⚡ Load Tester** — configurable concurrent query load testing with TPS measurement and latency percentiles
- **📊 Benchmark Dashboard** — comprehensive benchmarking suite with historical comparison
- **📉 Performance Regression Detector** — detect query performance degradation over time with alerting
- **🔍 Index Advisor** — analyze query workload and recommend optimal indexes with CREATE INDEX generation
- **💾 Tablespace Manager** — manage PostgreSQL tablespaces with size monitoring and object mapping
- **🔧 Configuration Tuner** — tune postgresql.conf parameters with recommendations based on hardware and workload

#### 🔍 PostgreSQL Internals (6 features)
- **🔒 Lock Inspector** — real-time view of all PostgreSQL locks with blocking chain visualization
- **📡 Connection Monitor** — monitor active connections with query text, duration, wait events, and kill capability
- **🧱 Bloat Analyzer** — identify table and index bloat with estimated wasted space and VACUUM recommendations
- **🍞 TOAST Inspector** — inspect TOAST storage for large objects with compression ratio and chunk details
- **🗂️ Partition Explorer** — visualize and manage table partitions with size distribution and partition pruning info
- **🔧 Access Method Inspector** — explore PostgreSQL access methods (B-tree, Hash, GiST, GIN, BRIN, etc.)

#### 📤 Import & Export (3 features)
- **📤 Export Manager** — export query results and tables to CSV, JSON, SQL, and Excel with formatting options
- **💾 Backup Manager** — manage database backups with scheduling, compression, and restore validation
- **📥 Data Import** — quick import for CSV files with auto-detection of delimiters and column types

#### 🏗️ Development & Collaboration (5 features)
- **🧪 Database Test Framework** — write and run assertions against database state, schema, and query results
- **🌐 REST API Generator** — auto-generate REST API endpoints from table definitions with CRUD operations
- **🏗️ Mini App Builder** — build simple CRUD applications from table schemas with auto-generated UI
- **👥 Live Collaboration** — real-time collaborative query editing with cursor sharing
- **🎤 Voice Query** — speak SQL queries using voice recognition with transcription and execution

#### 📋 Table Management (2 features)
- **📋 Table Templates** — pre-built table templates for common patterns (users, audit logs, e-commerce, etc.)
- **🐘 Materialized View Manager** — create, refresh, and monitor materialized views with scheduling

#### 🔊 UI Features
- **🐘 Function & Procedure Editor** — full-featured PL/pgSQL editor with syntax highlighting and test execution
- **📊 Dashboard** — home screen with database overview, recent activity, and quick actions
- **📊 Progress Dashboard** — track long-running operations with progress bars and ETA
- **🔔 Smart Notifications** — intelligent notification system for completed queries, errors, and alerts
- **🔊 Sound Effects** — optional audio feedback for query completion, errors, and achievements
- **🎬 Matrix Background** — animated cyberpunk matrix rain background effect
- **📊 SQL Autocomplete** — context-aware SQL autocompletion with table/column suggestions

### 🔒 Security

- **SQL injection prevention** — parameterized queries with `escId()` for identifiers and `escLit()` for literals throughout all 120+ components
- **XSS protection** — `escapeHtml()` applied to all dynamic HTML content rendering
- **Formula injection guards** — CSV export sanitizes cells starting with `=`, `+`, `-`, `@` to prevent spreadsheet formula injection
- **Race condition protection** — `queryIdRef` pattern ensures stale async results are discarded; `mountedRef` prevents state updates on unmounted components
- **No raw SQL interpolation** — enforced coding standard across the entire codebase
- **Encrypted connection storage** — saved connections vault uses encryption for passwords and sensitive fields

### 🏗️ Architecture

- **Tauri v2** framework — native desktop app, no Electron, minimal memory footprint
- **Rust backend** with `Mutex<Client>` state management for thread-safe PostgreSQL connections
- **React 19** with strict TypeScript — latest concurrent features, full type safety
- **Vite 6** build tooling — sub-second HMR, optimized production builds (~907KB gzipped bundle)
- **CodeMirror 6** — modular, extensible SQL editor with custom PostgreSQL completions
- **ErrorBoundary** on all modal components — graceful error recovery without app crashes
- **@tanstack/react-virtual** — virtualized rendering for tables with 100K+ rows
- **CSS custom properties** — theme system with runtime variable switching, no CSS-in-JS library
- **Release profile optimizations** — LTO, single codegen unit, symbol stripping, abort on panic

### 📦 Dependencies

#### Frontend
| Package | Version | Purpose |
|---------|---------|---------|
| react | ^19.0.0 | UI framework |
| @tauri-apps/api | ^2 | Rust ↔ JS bridge |
| @tauri-apps/plugin-dialog | ^2 | Native file dialogs |
| @tauri-apps/plugin-fs | ^2 | File system access |
| codemirror | ^6.0.0 | SQL editor |
| recharts | ^2.0.0 | Charts & visualization |
| react-icons | ^5.0.0 | Icon library |
| @tanstack/react-virtual | ^3.0.0 | Virtualized lists |
| typescript | ^5.0.0 | Type checking |
| vite | ^6.0.0 | Build tooling |

#### Backend (Rust)
| Crate | Version | Purpose |
|-------|---------|---------|
| tauri | 2 | App framework |
| postgres | 0.19 | PostgreSQL wire protocol |
| serde / serde_json | 1 | Serialization |
| tauri-plugin-dialog | 2 | Native dialogs |
| tauri-plugin-fs | 2 | File system |

[1.0.0]: https://github.com/USER/BADWOLF_POSTGRESQL/releases/tag/v1.0.0
