# Technical Specification - v0.1.0

## 1. Apps Overview

| App | Tech | Description |
|-----|------|-------------|
| `apps/api` | Go, GoFiber, MongoDB, Redis, centrifuge | Single backend service |
| `apps/admin-dashboard` | Next.js 14+, Ant Design, JavaScript | Platform admin panel |
| `apps/client-dashboard` | Next.js 14+, Ant Design, JavaScript, centrifuge-js | Agent workspace |
| `apps/widget` | Vanilla JS / Preact, centrifuge-js | Embeddable chat widget |

Monorepo structure:

```
/
├── docs/
│   └── v0.1.0/
├── apps/
│   ├── api/
│   ├── admin-dashboard/
│   ├── client-dashboard/
│   └── widget/
├── deployments/
│   ├── docker/
│   └── docker-compose.yml
└── scripts/
```

---

## 2. Backend — `apps/api`

Single Go binary. Domain separation via usecases dan interface types.

### 2.1 Tech Stack

| Component | Technology |
|-----------|-----------|
| Framework | GoFiber |
| Database | MongoDB 7 |
| Cache | Redis 7 |
| Realtime | centrifuge Go library (WebSocket) |
| Auth | JWT (self-issued, dual issuer) |
| Event bus | go-eventemitter (in-process) |
| Validation | go-playground/validator |
| File storage | Local FS / S3-compatible (env configurable) |

### 2.2 Project Structure

```
apps/api/src/
├── main.go
├── definitions/
│   ├── applications/
│   │   ├── app.go                    # AppContext (DI container)
│   │   └── response.go              # SuccessResponse, Meta
│   ├── enums/
│   │   └── role.go                  # ROLE.OWNER, ROLE.ADMIN, ROLE.AGENT, ROLE.VIEWER
│   ├── tickets/
│   │   ├── status.go                # STATUS_OPEN, STATUS_PENDING, etc
│   │   ├── priority.go
│   │   └── source.go
│   ├── conversations/
│   │   └── status.go                # STATUS_WAITING, STATUS_ACTIVE, STATUS_CLOSED
│   ├── contacts/
│   │   ├── channel-type.go          # CHANNEL_WIDGET, CHANNEL_EMAIL, etc
│   │   └── attribute-type.go
│   └── admin/
│       ├── role.go                  # ROLE_SUPER_ADMIN, ROLE_ADMIN
│       └── action.go               # Audit log action constants
├── drivers/
│   ├── mongo/
│   │   ├── interface.go
│   │   ├── mongo.go
│   │   └── models/
│   │       ├── interface.go         # IModels, Context, New(), MigrateView()
│   │       ├── organization.go
│   │       ├── user.go
│   │       ├── refresh-token.go
│   │       ├── ticket.go
│   │       ├── ticket-message.go
│   │       ├── ticket-category.go
│   │       ├── ticket-type.go
│   │       ├── conversation.go
│   │       ├── chat-message.go
│   │       ├── contact.go
│   │       ├── contact-attribute-definition.go
│   │       ├── admin.go
│   │       ├── admin-session.go
│   │       ├── admin-audit-log.go
│   │       └── platform-settings.go
│   ├── redis/
│   │   ├── interface.go
│   │   ├── create.go
│   │   ├── get.go
│   │   ├── delete.go
│   │   ├── ttl.go
│   │   └── incr.go
│   ├── centrifuge/
│   │   └── interface.go             # Centrifuge node setup + handlers
│   ├── event-emitter/
│   │   └── interface.go
│   └── file-storage/
│       ├── interface.go             # IFileStorage + New()
│       ├── local.go                 # Local FS implementation
│       └── s3.go                    # S3-compatible implementation
├── entities/
│   ├── organization.go
│   ├── user.go
│   ├── refresh-token.go
│   ├── ticket.go
│   ├── ticket-message.go
│   ├── ticket-category.go
│   ├── ticket-type.go
│   ├── conversation.go
│   ├── chat-message.go
│   ├── contact.go
│   ├── contact-attribute-definition.go
│   ├── admin.go
│   ├── admin-session.go
│   ├── admin-audit-log.go
│   └── platform-settings.go
├── helpers/
│   ├── application.go
│   ├── error-handler.go
│   ├── get_env.go
│   ├── recover.go
│   ├── base-controller/
│   ├── logger/
│   ├── requestor/
│   ├── serializers/
│   ├── validators/
│   └── utils/
│       ├── strings/
│       ├── structs/
│       ├── times/
│       ├── type/
│       ├── json/
│       └── mongo/
├── repositories/
│   ├── organization/
│   ├── user/
│   ├── refresh-token/
│   ├── ticket/
│   ├── ticket-message/
│   ├── ticket-category/
│   ├── ticket-type/
│   ├── conversation/
│   ├── chat-message/
│   ├── contact/
│   ├── contact-attribute-definition/
│   ├── admin/
│   ├── admin-session/
│   ├── admin-audit-log/
│   └── platform-settings/
├── usecases/
│   ├── auth/
│   ├── organization/
│   ├── ticket/
│   ├── ticket-message/
│   ├── ticket-category/
│   ├── ticket-type/
│   ├── conversation/
│   ├── chat-message/
│   ├── contact/
│   ├── contact-attribute-definition/
│   └── admin/
└── interfaces/
    ├── http-public/                 # Tenant API (tenant auth)
    │   ├── interface.go
    │   ├── launch.go
    │   ├── middlewares/
    │   │   ├── interface.go
    │   │   ├── tenant-authorization.go
    │   │   └── panic-recover.go
    │   ├── routes/v1/
    │   │   ├── interface.go
    │   │   ├── auth.go
    │   │   ├── organization.go
    │   │   ├── ticket.go
    │   │   ├── ticket-message.go
    │   │   ├── ticket-category.go
    │   │   ├── ticket-type.go
    │   │   ├── conversation.go
    │   │   ├── contact.go
    │   │   └── contact-attribute-definition.go
    │   └── controllers/v1/
    │       ├── interface.go
    │       ├── auth/
    │       ├── organization/
    │       ├── ticket/
    │       ├── ticket-message/
    │       ├── ticket-category/
    │       ├── ticket-type/
    │       ├── conversation/
    │       ├── contact/
    │       └── contact-attribute-definition/
    ├── http-private/                # Admin API (admin auth)
    │   ├── interface.go
    │   ├── launch.go
    │   ├── middlewares/
    │   │   ├── interface.go
    │   │   └── admin-authorization.go
    │   ├── routes/v1/
    │   │   ├── interface.go
    │   │   └── admin.go
    │   └── controllers/v1/
    │       └── admin/
    ├── ws/                          # WebSocket (centrifuge)
    │   ├── interface.go
    │   ├── launch.go
    │   └── handlers/
    │       ├── on-connecting.go     # Auth: verify JWT, set credentials
    │       ├── on-subscribe.go      # Channel authorization
    │       └── on-publish.go        # Message handling
    └── event/
        ├── interface.go
        ├── launch.go
        └── services/
            ├── interface.go
            └── sync-conversation.go
```

### 2.3 Bootstrap (main.go)

```go
switch os.Getenv("INTERFACE") {
case "HTTP_PUBLIC":
    HttpPublic.New(&appContext).Launch()
case "HTTP_PRIVATE":
    HttpPrivate.New(&appContext).Launch()
case "WS":
    Ws.New(&appContext).Launch()
case "SEED_ADMIN":
    SeedAdmin.New(&appContext).Run()
case "MIGRATE_VIEW":
    mongo.MigrateView()
}
```

> Untuk development, bisa launch semua interface dalam 1 process. Untuk production, bisa split per container via `INTERFACE` env var.
> 
> `SEED_ADMIN` membuat admin pertama dari env vars `SEED_ADMIN_EMAIL`, `SEED_ADMIN_PASSWORD`, `SEED_ADMIN_NAME`. Skip jika admin sudah ada.

### 2.4 MongoDB Collections

#### Tenant collections (org_id scoped)
| Collection | Domain |
|------------|--------|
| `organizations` | Organization |
| `users` | Auth |
| `refresh_tokens` | Auth |
| `tickets` | Ticketing |
| `ticket_messages` | Ticketing |
| `ticket_categories` | Ticketing |
| `ticket_types` | Ticketing |
| `conversations` | Chat |
| `chat_messages` | Chat |
| `contacts` | Contact |
| `contact_attribute_definitions` | Contact |

#### Platform collections (no org_id)
| Collection | Domain |
|------------|--------|
| `admins` | Admin |
| `admin_sessions` | Admin |
| `admin_audit_logs` | Admin |
| `platform_settings` | Admin |

### 2.5 Dual Auth

| Aspect | Tenant | Admin |
|--------|--------|-------|
| JWT issuer | `platform-tenant` | `platform-admin` |
| JWT secret env | `JWT_TENANT_SECRET` | `JWT_ADMIN_SECRET` |
| User collection | `users` | `admins` |
| Session collection | `refresh_tokens` | `admin_sessions` |
| Middleware | `tenant-authorization.go` | `admin-authorization.go` |
| Interface | `http-public` | `http-private` |

### 2.6 Centrifuge (WebSocket)

Channel namespaces:

| Channel pattern | Purpose | Who subscribes |
|----------------|---------|----------------|
| `org:{org_id}` | Org-wide events (new conversation in queue, agent status) | All online agents in org |
| `conversation:{conv_id}` | Conversation messages, typing, read receipts | Claimed agent + contact |
| `user:{user_id}` | Personal notifications | Individual user |

Auth flow:
- Agent: connect with tenant JWT → verify in `OnConnecting` → set credentials
- Widget (end-user): connect with connection token (short-lived, issued by REST API) → verify in `OnConnecting`
- Channel subscribe: validated in `OnSubscribe` (check org membership, conversation ownership)

### 2.7 File Storage Driver

```go
type IFileStorage interface {
    Upload(ctx context.Context, params UploadParams) (*FileInfo, error)
    Delete(ctx context.Context, key string) error
    GetURL(key string) string
}
```

Switch via `FILE_STORAGE_MODE` env: `local` atau `s3`.

---

## 3. Admin Dashboard — `apps/admin-dashboard`

### 3.1 Tech Stack

- Next.js 14+ (App Router, JavaScript)
- Ant Design (UI Library)
- Light & Dark mode (mandatory)
- CSS Modules
- Service layer pattern per backend service

### 3.2 Project Structure

```
apps/admin-dashboard/src/
├── app/
│   ├── layout.js
│   ├── (auth)/
│   │   └── login/
│   │       └── page.js
│   ├── (dashboard)/
│   │   ├── layout.js
│   │   ├── page.js                    # Dashboard overview
│   │   ├── organizations/
│   │   │   ├── page.js
│   │   │   └── [id]/
│   │   │       └── page.js
│   │   ├── users/
│   │   │   ├── page.js
│   │   │   └── [id]/
│   │   │       └── page.js
│   │   ├── settings/
│   │   │   └── page.js
│   │   └── audit-logs/
│   │       └── page.js
│   ├── loading.js
│   ├── error.js
│   └── not-found.js
├── components/
│   ├── common/
│   ├── layouts/
│   │   └── DashboardLayout.js
│   ├── providers/
│   │   ├── ThemeProvider.js
│   │   └── AuthProvider.js
│   ├── organizations/
│   └── users/
├── lib/
│   ├── hooks/
│   │   ├── useAuth.js
│   │   └── useTheme.js
│   └── utils/
│       ├── format.js
│       └── constants.js
├── services/
│   ├── base-client.js
│   └── admin-service/
│       ├── auth.js
│       ├── organizations.js
│       ├── users.js
│       ├── settings.js
│       ├── audit-logs.js
│       └── index.js
├── styles/
│   └── globals.css
└── middleware.js
```

Calls only `/v1/admin/*` endpoints. Separate JWT storage from client dashboard.

---

## 4. Client Dashboard — `apps/client-dashboard`

### 4.1 Tech Stack

- Next.js 14+ (App Router, JavaScript)
- Ant Design (UI Library)
- centrifuge-js (WebSocket client)
- Light & Dark mode (mandatory)
- CSS Modules
- Service layer pattern per backend service

### 4.2 Project Structure

```
apps/client-dashboard/src/
├── app/
│   ├── layout.js
│   ├── (auth)/
│   │   ├── login/
│   │   │   └── page.js
│   │   └── register/
│   │       └── page.js
│   ├── (dashboard)/
│   │   ├── layout.js
│   │   ├── page.js                    # Dashboard overview
│   │   ├── tickets/
│   │   │   ├── page.js
│   │   │   ├── new/
│   │   │   │   └── page.js
│   │   │   └── [id]/
│   │   │       └── page.js
│   │   ├── conversations/
│   │   │   ├── page.js               # 3 tabs: Waiting, On Progress, History
│   │   │   └── [id]/
│   │   │       └── page.js
│   │   ├── contacts/
│   │   │   ├── page.js
│   │   │   └── [id]/
│   │   │       └── page.js
│   │   ├── settings/
│   │   │   ├── page.js
│   │   │   ├── members/
│   │   │   │   └── page.js
│   │   │   ├── widget/
│   │   │   │   └── page.js
│   │   │   ├── ticket-categories/
│   │   │   │   └── page.js
│   │   │   ├── ticket-types/
│   │   │   │   └── page.js
│   │   │   └── contact-attributes/
│   │   │       └── page.js
│   │   └── profile/
│   │       └── page.js
│   ├── loading.js
│   ├── error.js
│   └── not-found.js
├── components/
│   ├── common/
│   ├── layouts/
│   │   └── DashboardLayout.js
│   ├── providers/
│   │   ├── ThemeProvider.js
│   │   ├── AuthProvider.js
│   │   └── SocketProvider.js          # centrifuge-js connection
│   ├── tickets/
│   ├── chat/
│   │   ├── ConversationTabs.js
│   │   ├── WaitingList.js
│   │   ├── OnProgressList.js
│   │   ├── HistoryList.js
│   │   ├── ChatWindow.js
│   │   ├── MessageBubble.js
│   │   └── ChatInput.js
│   ├── contacts/
│   └── forms/
├── lib/
│   ├── hooks/
│   │   ├── useAuth.js
│   │   ├── useSocket.js              # centrifuge-js hook
│   │   ├── useTheme.js
│   │   └── useOrganization.js
│   └── utils/
│       ├── format.js
│       ├── constants.js
│       └── centrifuge.js             # centrifuge client setup
├── services/
│   ├── base-client.js
│   ├── auth-service/
│   │   ├── login.js
│   │   ├── register.js
│   │   ├── profile.js
│   │   └── index.js
│   ├── ticket-service/
│   │   ├── tickets.js
│   │   ├── messages.js
│   │   ├── categories.js
│   │   ├── types.js
│   │   └── index.js
│   ├── conversation-service/
│   │   ├── conversations.js
│   │   └── index.js
│   ├── contact-service/
│   │   ├── contacts.js
│   │   ├── attributes.js
│   │   └── index.js
│   └── organization-service/
│       ├── organizations.js
│       ├── members.js
│       └── index.js
├── styles/
│   └── globals.css
└── middleware.js
```

Calls `/v1/*` tenant endpoints + connects to WebSocket for realtime.

---

## 5. Embeddable Widget — `apps/widget`

### 5.1 Tech Stack

- Vanilla JS / Preact (lightweight)
- centrifuge-js (WebSocket client)
- Rendered inside iframe (CSS isolation)
- Build output: `sdk.js` (~5KB) + `widget.js` (~30KB) + `widget.css` (~5KB)

### 5.2 Structure

```
apps/widget/
├── src/
│   ├── sdk.js                 # Loader script (embed code)
│   ├── widget.js              # Main widget app
│   ├── components/
│   │   ├── Launcher.js        # Floating button
│   │   ├── ChatWindow.js
│   │   ├── MessageList.js
│   │   ├── MessageInput.js
│   │   ├── PreChatForm.js
│   │   └── OfflineForm.js
│   ├── services/
│   │   ├── api.js             # REST API calls
│   │   └── socket.js          # centrifuge-js connection
│   └── styles/
│       └── widget.css
├── dist/                      # Build output
├── package.json
└── webpack.config.js          # atau vite.config.js
```

### 5.3 Embed Code

```html
<script>
  (function(w, d, s, o) {
    w.SupportWidget = o;
    w[o] = w[o] || function() { (w[o].q = w[o].q || []).push(arguments); };
    var js = d.createElement(s); js.async = 1;
    js.src = 'https://widget.example.com/sdk.js';
    d.head.appendChild(js);
  })(window, document, 'script', 'sw');
  sw('init', { orgId: 'ORG_ID' });
</script>
```

---

## 6. Deployment

### 6.1 Containers

| Container | Image | Port |
|-----------|-------|------|
| api (http-public) | Go binary | 8080 |
| api (http-private) | Go binary | 8081 |
| api (ws) | Go binary | 8082 |
| admin-dashboard | Next.js standalone | 3000 |
| client-dashboard | Next.js standalone | 3001 |
| widget | Nginx static | 8083 |
| mongodb | mongo:7 | 27017 |
| redis | redis:7-alpine | 6379 |
| nginx | nginx:alpine | 80/443 |

> API containers share same Go binary, differentiated by `INTERFACE` env var.

### 6.2 Key Environment Variables

| Variable | Description |
|----------|-------------|
| `INTERFACE` | `HTTP_PUBLIC` / `HTTP_PRIVATE` / `WS` / `SEED_ADMIN` / `MIGRATE_VIEW` |
| `DATABASE_URI` | MongoDB connection string |
| `REDIS_HOST`, `REDIS_PORT` | Redis connection |
| `JWT_TENANT_SECRET` | JWT secret for tenant auth |
| `JWT_ADMIN_SECRET` | JWT secret for admin auth |
| `FILE_STORAGE_MODE` | `local` / `s3` |
| `FILE_STORAGE_*` | S3 config (endpoint, bucket, keys) |
| `CENTRIFUGE_SECRET` | Secret for centrifuge connection tokens |
| `SEED_ADMIN_EMAIL` | Email for first admin (used by SEED_ADMIN) |
| `SEED_ADMIN_PASSWORD` | Password for first admin |
| `SEED_ADMIN_NAME` | Name for first admin |
