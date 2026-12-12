# openGRC

openGRC is a self-hosted internal audit management application
for Kestrel Supply Co., a fictional company.

## Project Overview

The application supports the internal audit lifecycle:

- Audit planning
- Risk and control management
- Evidence collection
- Control testing
- Audit findings
- Remediation tracking
- AI-assisted audit documentation
- Final audit reporting

AI-generated content must be reviewed and approved by an authorised
human before it becomes an approved audit record.

## Technology Stack

The project is designed to use:

- Frontend: Next.js and TypeScript
- Backend: Python and FastAPI
- Database: PostgreSQL
- Containerisation: Docker
- Orchestration: Docker Compose
- AI integration: Groq API
- CI/CD: GitHub Actions

## Development Requirements

- Docker and Docker Compose
- Git
- Python (backend development)
- Node.js (frontend development)

## Environment Configuration

Copy `.env.example` to `.env` and configure the required
environment variables locally.

Never commit `.env` or actual API credentials.

## Demo Data

All demonstration data must be fictional and generated
for Kestrel Supply Co.

Use only reserved fictional email addresses under
the `kestrel.example` domain.

## Project Status

Initial repository setup.

## Security

- Do not commit secrets or credentials.
- Do not use real company or personal data.
- Keep environment-specific configuration outside source control.
