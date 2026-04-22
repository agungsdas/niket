# Project Conventions

## Documentation Structure

Dokumentasi dikelompokkan per version di folder `docs/`:

```
docs/
└── v{major}.{minor}.{patch}/
    ├── PRD.md                    # Product Requirements Document (what to build)
    ├── TECH-SPEC.md              # Technical Specification (how to build)
    ├── DATA-MODEL.md             # Entity definitions, relationships, indexes, ERD (Mermaid)
    ├── API-SPEC.md               # All endpoints: method, path, auth, role, request/response
    ├── GLOSSARY.md               # Istilah & definisi untuk konsistensi naming
    └── CHANGELOG.md              # Decision log & perubahan keputusan (optional)
```

- PRD berisi business requirements murni — tanpa code, tanpa technical detail
- TECH-SPEC berisi arsitektur, project structure, tech stack, deployment
- DATA-MODEL berisi semua entity definitions (fields, types, tags), relationships antar entity (ERD via Mermaid), dan MongoDB indexes. Single source of truth untuk data layer
- API-SPEC berisi daftar lengkap semua REST endpoints (method, path, auth requirement, role, request body, response body). Reference utama untuk frontend-backend contract
- GLOSSARY berisi definisi istilah yang dipakai di project (conversation, ticket, contact, claim, channel, tenant, dll). Penting untuk konsistensi naming di code dan docs
- CHANGELOG berisi tracking perubahan keputusan design/arsitektur beserta alasannya (optional, tapi recommended)
- Setiap version punya folder sendiri (e.g., `docs/v0.1.0/`, `docs/v0.2.0/`)

## Kiro Spec Structure

Specs dikelompokkan per version dengan running number:

```
.kiro/specs/
└── v{major}.{minor}.{patch}/
    └── {running-number}-{description}/
        ├── .config.kiro
        ├── requirements.md
        ├── design.md
        └── tasks.md
```

Contoh:
```
.kiro/specs/v0.1.0/
├── 01-api-foundation/
├── 02-contact/
├── 03-ticketing/
├── 04-chat/
├── 05-admin/
├── 06-client-dashboard/
├── 07-admin-dashboard/
├── 08-widget/
└── 09-deployment/
```

Rules:
- Running number 2 digit, zero-padded (01, 02, ..., 09, 10)
- Description pakai kebab-case
- Running number = urutan build (dependency order)
- Feature name untuk spec file paths: `v{version}/{running-number}-{description}` (e.g., `v0.1.0/01-api-foundation`)

## Monorepo Structure

```
/
├── docs/                         # Dokumentasi per version
├── apps/
│   ├── api/                      # Go backend (single binary)
│   ├── admin-dashboard/          # Next.js admin panel
│   ├── client-dashboard/         # Next.js agent workspace
│   └── widget/                   # Embeddable JS widget
├── deployments/                  # Docker, compose, nginx
└── scripts/                      # Build, seed, migration
```
