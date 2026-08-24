# Contributing Guide

Thank you for contributing to the Legal Metrology AI Compliance System. Please follow the guidelines below to keep the project organized and minimize merge conflicts.

## Getting Started

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd legal-metrology-ai
   ```

2. Set up your environment:
   ```bash
   cp .env.example .env
   ```

3. Switch to the `develop` branch:
   ```bash
   git checkout develop
   git pull origin develop
   ```

## Development Workflow

### 1. Pull the Latest `develop` Branch

```bash
git checkout develop
git pull origin develop
```

### 2. Create or Switch to Your Assigned Feature Branch

```bash
git checkout member1-scanner   # Replace with your assigned branch
```

If the branch doesn't exist yet:

```bash
git checkout -b member1-scanner develop
```

### 3. Work Inside Your Assigned Module

Each team member should primarily work within their own module:

| Branch               | Module Directory       |
|----------------------|------------------------|
| `member1-scanner`    | `modules/scanner/`     |
| `member2-extraction` | `modules/extraction/`  |
| `member3-compliance` | `modules/compliance/`  |
| `member4-platform`   | `modules/platform/`    |
| `member5-dashboard`  | `modules/dashboard/`   |
| `member6-reports`    | `modules/reports/`     |

### 4. Test Your Changes

Run any relevant tests before committing:

```bash
# Run module-specific tests (path depends on your module)
# Example:
# cd modules/scanner && npm test
```

### 5. Commit with a Clear Message

Use descriptive commit messages:

```bash
git add .
git commit -m "scanner: add image upload endpoint"
```

**Commit message format:** `<module>: <short description>`

Examples:
- `scanner: add image preprocessing pipeline`
- `extraction: integrate Tesseract OCR`
- `compliance: add MRP validation rule`
- `platform: set up database schema`
- `dashboard: create compliance results page`
- `reports: add PDF generation template`
- `shared: update scan-request schema`

### 6. Push to Your Branch

```bash
git push origin member1-scanner
```

### 7. Create a Pull Request to `develop`

- Go to the repository on GitHub.
- Create a Pull Request from your branch to `develop`.
- Fill in the PR template.
- Request review from the team leader or relevant module owner.

### 8. Do Not Directly Push to `main`

The `main` branch is reserved for stable releases only. All development goes through `develop`.

## Important Rules

- **Stay in your lane:** Modify only your assigned module unless agreed by the team.
- **Shared changes need approval:** Do not modify `shared/schemas/` without team discussion.
- **No secrets in code:** Use environment variables for API keys, passwords, and configuration.
- **Small commits:** Keep commits focused on a single change.
- **Document cross-module changes:** If your change affects another module, document it and notify the owner.

See [PROJECT_RULES.md](PROJECT_RULES.md) for the complete set of collaboration rules.
