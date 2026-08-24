# Legal Metrology AI Compliance System

> An AI-assisted software system that analyzes images of packaged commodities and checks compliance with the Legal Metrology (Packaged Commodities) Rules.

## Problem Statement

Packaged commodities in India must comply with the **Legal Metrology (Packaged Commodities) Rules**, which mandate specific declarations on product labels — including product name, manufacturer details, net quantity, MRP, date of manufacture/expiry, and more.

Manual inspection of product labels is time-consuming, error-prone, and does not scale. There is a need for an automated, AI-powered system that can analyze product images and verify compliance against these rules.

## Key Objective

Build a modular, AI-assisted compliance checking system that:

- Accepts product images (upload or camera scan)
- Extracts label declarations using OCR and AI/Vision models
- Validates extracted information against Legal Metrology rules
- Generates compliance reports with evidence

## High-Level Architecture

```
┌─────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   Scanner   │───▶│  Extraction  │───▶│  Compliance  │───▶│   Reports    │
│   Module    │    │   Module     │    │   Module     │    │   Module     │
└─────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
       │                                      │                    │
       └──────────────┬───────────────────────┘                    │
                      ▼                                            │
              ┌──────────────┐    ┌──────────────┐                 │
              │   Platform   │───▶│  Dashboard   │◀────────────────┘
              │   Module     │    │   Module     │
              └──────────────┘    └──────────────┘
```

> **Note:** Detailed architecture diagrams will be added in `docs/architecture/` as the project evolves.

## Repository Structure

```
legal-metrology-ai/
│
├── .github/                  # GitHub configuration
│   ├── CODEOWNERS
│   └── pull_request_template.md
│
├── apps/
│   └── web/                  # Web application (future)
│
├── modules/
│   ├── scanner/              # Image upload, scanning, preprocessing
│   ├── extraction/           # OCR, AI extraction, declaration parsing
│   ├── compliance/           # Legal Metrology rules and validation
│   ├── platform/             # Backend APIs, database, auth
│   ├── dashboard/            # UI, analytics, inspection history
│   └── reports/              # PDF reports and evidence
│
├── shared/                   # Shared schemas, contracts, constants
│   ├── schemas/              # JSON schema definitions
│   ├── contracts/            # Interface contracts between modules
│   └── constants/            # Shared constants and enums
│
├── data/                     # Sample data, annotations, synthetic data
├── tests/                    # Integration and end-to-end tests
├── docs/                     # Documentation
├── scripts/                  # Utility scripts
│
├── PROJECT_RULES.md          # Team collaboration rules
├── CONTRIBUTING.md           # Contribution guidelines
├── .gitignore
├── .env.example
└── docker-compose.yml
```

## Team Module Ownership

| Module             | Owner    | Responsibility                                      |
|--------------------|----------|-----------------------------------------------------|
| `modules/scanner/`    | Member 1 | Image upload, camera scanning, preprocessing        |
| `modules/extraction/` | Member 2 | OCR integration, AI/Vision extraction               |
| `modules/compliance/` | Member 3 | Legal Metrology rules, validation, scoring          |
| `modules/platform/`   | Member 4 | Backend APIs, database, authentication              |
| `modules/dashboard/`  | Member 5 | Compliance results UI, analytics, dashboard         |
| `modules/reports/`    | Member 6 | PDF reports, evidence attachments, demo data        |

## Git Branch Strategy

```
main                          # Stable releases only
└── develop                   # Active development
    ├── member1-scanner
    ├── member2-extraction
    ├── member3-compliance
    ├── member4-platform
    ├── member5-dashboard
    └── member6-reports
```

- **main** — Production-ready, stable versions only.
- **develop** — Integration branch for all active development.
- **member branches** — Each member works on their assigned branch and creates PRs to `develop`.

## Development Workflow

1. Pull the latest `develop` branch.
2. Switch to your assigned feature branch (e.g., `member1-scanner`).
3. Work inside your assigned module directory.
4. Test your changes locally.
5. Commit with a clear, descriptive message.
6. Push to your branch.
7. Create a Pull Request targeting `develop`.
8. **Never push directly to `main`.**

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

## Setup Instructions

> **Note:** The project is currently in the scaffolding phase. Full setup instructions will be added once the technology stack is finalized.

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd legal-metrology-ai
   ```

2. Copy the environment template:
   ```bash
   cp .env.example .env
   ```

3. Follow the README inside your assigned module for module-specific setup.

## Technology Stack

> **Status: To Be Finalized**

The technology stack will be decided collaboratively by the team. Potential candidates include:

| Layer              | Candidates (TBD)                          |
|--------------------|-------------------------------------------|
| Frontend           | React, Next.js, or similar                |
| Backend            | Node.js, Python (FastAPI/Flask), or similar |
| OCR/AI             | Tesseract, Google Vision, OpenAI, or similar |
| Database           | PostgreSQL, MongoDB, or similar            |
| Report Generation  | PDFKit, ReportLab, or similar              |
| Containerization   | Docker, Docker Compose                     |
| CI/CD              | GitHub Actions                             |

## License

To be determined.
