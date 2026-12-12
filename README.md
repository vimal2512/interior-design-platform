# Interior Design Services, Material Configuration & Estimation Platform

A full-stack monorepo for managing interior design service catalogs, material and finish configurations, and project cost estimation.

## Monorepo Layout

```text
interior-project/
├── backend/                 # NestJS + TypeScript backend API (Phase 0+)
├── frontend/                # React + Vite + TypeScript client (planned for future phase)
├── docs/                    # Architecture, workflow, and engineering documentation
│   └── GIT_WORKFLOW.md      # Gitflow branching model & Conventional Commits guide
├── .github/                 # PR and issue templates
├── .editorconfig            # Cross-editor formatting rules
├── .gitattributes           # Cross-platform line-ending normalization
└── .gitignore               # Monorepo ignore rules
```

## Tech Stack Summary

| Layer | Technology | Status |
| :--- | :--- | :--- |
| **Backend API** | NestJS, TypeScript (strict mode), Node.js, npm | Phase 0 initialized |
| **Frontend Web** | React, Vite, TypeScript | Planned (future phase) |
| **Version Control** | Git + Gitflow (`main`, `develop`, `feature/*`) | Active |

## Phase 0 Quickstart

### Prerequisites

- **Node.js** (LTS recommended) and **npm**
- **Git**

### Clone the Repository

```bash
git clone https://github.com/vimal2512/interior-design-platform.git
cd interior-design-platform
```

### Running the Backend (`backend/`)

```bash
cd backend
npm install
npm run build
npm run start:dev
```

Once running, the default Phase 0 server listens on `http://localhost:3000/` and returns `Hello World!`.

### Verification Commands (`backend/`)

```bash
npm run build      # Compile TypeScript
npm run lint       # Run oxlint
npm test           # Run unit tests (Vitest)
npm run test:e2e   # Run end-to-end tests (Vitest)
```

## Gitflow Branch Overview

This repository follows the industry-standard **Gitflow** workflow:

- `main` — Production-ready releases only (protected).
- `develop` — Integration branch for completed features awaiting the next release (protected).
- `feature/*` — Short-lived branches created from `develop` for new features or phases (e.g., `feature/phase-0-nestjs-init`).
- `release/*` — Release stabilization branches created from `develop` and merged into `main` and `develop`.
- `hotfix/*` — Urgent production fixes branched from `main` and merged into `main` and `develop`.

See [docs/GIT_WORKFLOW.md](docs/GIT_WORKFLOW.md) for the complete branching guide, Conventional Commits specification, Pull Request rules, and recommended GitHub Branch Protection settings.
