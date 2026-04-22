# PRD - SaaS Ticketing & Omni-Chat Platform v0.1.0 (MVP)

## 1. Overview

Platform SaaS untuk ticketing dan omni-chat yang mirip Zendesk. Mendukung multi-organization, dengan embeddable widget untuk web. Platform ini memungkinkan tim support mengelola tiket dan percakapan realtime dengan customer dalam satu tempat.

## 2. Goals

- Menyediakan sistem ticketing yang bisa di-manage per organization
- Menyediakan live chat (omni-chat) antara end-user dan agent
- Mendukung multi-organization (multi-tenant) dengan data terisolasi
- Menyediakan embeddable widget yang bisa dipasang di website customer
- Menyediakan admin dashboard terpisah untuk platform management
- Self-hosted deployment via container

## 3. User Roles

### Platform Level
- **Super Admin** — Mengelola seluruh platform, semua organization, dan platform settings
- **Admin** — Membantu super admin mengelola platform

### Organization Level (Tenant)
- **Owner** — Full control atas organization, termasuk billing dan settings
- **Admin** — Mengelola settings, agents, tickets, dan chat
- **Agent** — Handle tickets dan chat conversations
- **Viewer** — Read-only access ke tickets dan contacts

### External
- **End-user (Contact)** — Customer yang berinteraksi via widget atau channel lain

## 4. Features

### 4.1 Multi-Organization

- Setiap organization adalah tenant yang terisolasi
- Register organization baru dengan nama, slug, dan owner pertama
- Organization profile: nama, logo, deskripsi, timezone, locale
- Organization settings: business hours, widget appearance, notification preferences
- Member management: invite via email, assign roles, deactivate/remove
- Minimal 1 Owner per organization, ownership bisa di-transfer
- Organization bisa di-suspend atau di-delete (soft delete, data retained 30 hari)

### 4.2 Authentication & Authorization

- Register dan login dengan email + password
- JWT-based authentication (access token + refresh token)
- Satu user bisa belong ke multiple organizations dengan role berbeda
- Organization context switching (user pilih org aktif)
- Password reset via email
- Multi-device support, force logout dari semua devices
- Auth untuk platform admin **terpisah** dari tenant users (data, session, dan credentials tidak tercampur)

### 4.3 Ticketing

#### 4.3.1 Ticket Management
- Create ticket dari agent, admin, atau end-user (via widget/API)
- Ticket memiliki: subject, description, status, priority, category, type, tags
- Ticket number auto-increment per organization (e.g., ACME-001, ACME-002)
- Assign ticket ke agent (manual atau auto round-robin)
- Re-assign dan unassign ticket
- Soft delete ticket

#### 4.3.2 Ticket Status Flow
```
Open → Pending → In Progress → Resolved → Closed
```
- Bisa reopen dari Pending, In Progress, atau Resolved
- Closed hanya bisa di-set jika sudah Resolved minimal 24 jam, atau manual close oleh admin

#### 4.3.3 Ticket Conversation
- Public replies (visible ke end-user)
- Internal notes (hanya visible untuk agents)
- Attachment support (images, files)
- Attachment storage configurable: local file system atau S3-compatible object storage

#### 4.3.4 Ticket Category
- CRUD categories per organization
- Hierarchical (parent-child, 1 level deep)
- Activate/deactivate category
- Default categories saat org pertama kali dibuat
- Category yang masih dipakai tidak bisa di-delete

#### 4.3.5 Ticket Type
- CRUD types per organization (e.g., Bug, Feature Request, Question, Incident)
- Activate/deactivate type
- Satu type bisa di-set sebagai default per org
- Default types saat org pertama kali dibuat
- Type yang masih dipakai tidak bisa di-delete

#### 4.3.6 Ticket Filtering & Search
- Filter by: status, priority, assignee, category, type, tags, date range
- Full-text search pada subject dan conversation
- Saved filters / views

### 4.4 Live Chat (Omni-Chat)

#### 4.4.1 Conversation Lifecycle
- Conversation bersifat persistent per contact per organization
- Saat end-user chat, system cek apakah ada open conversation untuk contact tersebut
  - Jika tidak ada → buat new conversation
  - Jika sudah ada (waiting/active) → lanjutkan conversation existing
- Conversation dianggap closed **hanya** jika agent secara eksplisit meng-close nya
- Tidak ada auto-close berdasarkan waktu
- Setelah closed, jika contact chat lagi → buat new conversation baru

#### 4.4.2 Claim-Based System
- Chat menggunakan sistem **claim**, bukan auto-assign
- Conversation baru masuk ke queue organization (status: waiting)
- Semua online agents di org bisa melihat conversation di queue
- Agent harus claim conversation secara manual
- Satu conversation hanya bisa di-claim oleh **1 agent**
- Agent bisa release conversation kembali ke queue
- Agent bisa transfer conversation ke agent lain

#### 4.4.3 Agent Status
- Agent bersifat org-level (status per organization)
- Status: online, away, offline
- Status otomatis jadi offline saat disconnect/logout
- Max concurrent conversations per agent: configurable per org (default: 5)
- Agent yang sudah max concurrent tidak bisa claim conversation baru

#### 4.4.4 Realtime Messaging
- Realtime messaging antara end-user dan agent
- Typing indicator
- Read receipts (delivered, read)
- File/image attachment

#### 4.4.5 Chat-to-Ticket (Optional)
- Chat TIDAK otomatis menjadi ticket
- Agent bisa memilih untuk membuat ticket dari conversation
- Saat ticket dibuat, agent bisa set subject, priority, category, type
- System message otomatis dikirim ke chat conversation dengan info ticket (nomor + link)
- Conversation tetap bisa dilanjutkan setelah ticket dibuat
- Satu conversation bisa di-link ke multiple tickets

#### 4.4.6 Offline Messaging
- Jika tidak ada agent online di org, tampilkan offline form di widget
- Offline message otomatis jadi ticket
- Auto-reply message configurable per organization

### 4.5 Contact Management

#### 4.5.1 Contact
- Contact adalah representasi end-user/customer per organization
- Contact otomatis dibuat saat end-user pertama kali chat via widget
- Agent juga bisa create contact secara manual
- Contact memiliki: name, email, phone, avatar, tags
- Soft delete contact

#### 4.5.2 Custom Attributes
- Organization bisa define custom attribute fields (e.g., "divisi", "company", "plan", "region")
- Attribute types: string, number, boolean, date, select (predefined options)
- Attributes bisa required atau optional
- Attributes bisa di-filter dan di-search

#### 4.5.3 Multi-Channel
- Setiap contact bisa punya multiple channel identities
- Channel types: widget, email, telegram, whatsapp, API, dll
- Setiap channel menyimpan identifier unik (email, phone, telegram user id, etc)
- Conversation history per channel tetap terhubung ke contact yang sama

#### 4.5.4 Contact Merge
- Agent bisa merge 2 contact yang ternyata orang yang sama
- Merge menggabungkan: channels, conversations, tickets, attributes
- Primary contact dipilih, secondary contact di-soft delete
- Merge bersifat irreversible

#### 4.5.5 Contact History
- View semua conversations dari contact (across channels)
- View semua tickets dari contact
- Activity timeline

### 4.6 Platform Administration

Platform admin terpisah dari tenant — data, auth, dan session tidak tercampur.

#### 4.6.1 Dashboard
- Total organizations (active, suspended)
- Total users across platform
- Total tickets & conversations (aggregate)
- Growth charts

#### 4.6.2 Organization Management
- List, view detail, suspend, reactivate, delete organizations
- View organization stats (members, tickets, conversations)

#### 4.6.3 User Management
- List semua users across platform
- View user detail (memberships, activity)
- Deactivate/reactivate user
- Force reset password

#### 4.6.4 Platform Settings
- Default organization settings template
- Email configuration (SMTP)
- File upload limits
- Rate limiting
- Maintenance mode

#### 4.6.5 Audit Logs
- Semua admin actions di-log
- Filter by admin, action type, date range

### 4.7 Embeddable Widget

#### 4.7.1 Live Chat
- Realtime chat dengan agent
- Typing indicator
- Message history (persistent across page navigations)
- File/image attachment

#### 4.7.2 Offline Form
- Tampil jika tidak ada agent online
- Form: name, email, subject, message
- Submit → auto-create ticket

#### 4.7.3 Pre-chat Form
- Configurable form sebelum mulai chat
- Collect: name, email, custom fields (optional)
- Skip jika user sudah identified

#### 4.7.4 Customization
- Primary color, position (bottom-right/left), welcome message
- Launcher icon/text
- Configurable via organization settings

#### 4.7.5 Visitor Identification
- Anonymous visitor tracking via cookie
- Identified visitor via pre-chat form atau API
- Visitor context: current page URL, browser info

### 4.8 Client Dashboard (Agent Workspace)

#### 4.8.1 Dashboard Overview
- Open tickets count, unassigned tickets, active conversations
- My tickets (assigned to current agent)
- Recent activity feed

#### 4.8.2 Ticket Management
- Ticket list dengan filters
- Ticket detail view dengan conversation thread
- Create, reply, change status/priority/assignee, add tags
- Bulk actions

#### 4.8.3 Live Chat
- 3 tab view:
  - **Waiting** — conversations di queue belum di-claim (sorted oldest first)
  - **On Progress** — conversations yang sedang di-handle oleh current agent
  - **History** — semua conversations closed (sorted by last message desc)
- Chat interface dengan realtime messaging
- Claim, release, transfer, create ticket dari conversation

#### 4.8.4 Contacts
- Contact list dengan search & filter
- Contact detail: profile, custom attributes, channels, conversation history, ticket history, timeline
- Create/edit contact, add/remove channels, merge contacts

#### 4.8.5 Organization Settings (Admin/Owner only)
- Organization profile, member management, business hours
- Widget customization (preview)
- Ticket categories & types management
- Contact attribute definitions management
- Agent max concurrent conversations

#### 4.8.6 Agent Profile
- Update profile (name, avatar)
- Online/away/offline status control
- Switch organization

### 4.9 Admin Dashboard

- Terpisah dari client dashboard (app berbeda)
- Hanya bisa diakses oleh platform admin
- Login terpisah dari tenant users
- Features: dashboard overview, org management, user management, platform settings, audit logs

## 5. Non-Functional Requirements

- Self-hosted deployment via container (Docker)
- Monorepo structure
- File storage configurable: local file system atau S3-compatible
- Realtime communication via WebSocket (centrifuge Go library)
- Multi-tenant shared database dengan data isolation per organization
- Platform admin data terisolasi dari tenant data

## 6. Out of Scope (v0.1.0)

- SLA management
- Canned responses / macros
- Knowledge base
- Mobile SDKs (Android, iOS, Flutter)
- Analytics & reporting
- Customer satisfaction surveys
- Third-party integrations (Slack, Email channel, WhatsApp channel)
- Billing & subscription management
- Multi-language support (i18n)

## 7. Roadmap

| Version | Scope |
|---------|-------|
| v0.1.0 | MVP: Core ticketing, chat, multi-org, basic dashboards, widget |
| v0.2.0 | SLA management, canned responses, knowledge base |
| v0.3.0 | Mobile SDKs (Android, iOS, Flutter) |
| v0.4.0 | Analytics & reporting, customer satisfaction |
| v0.5.0 | Marketplace, integrations (Slack, Email, WhatsApp) |
