# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]
### All sections: Added / Changed / Deprecated / Removed / Fixed / Security

## [0.2.0] - 2026-12-31

### Added

- `User` and `Position` models, async SQLAlchemy session and the first Alembic migration
- User registration (`POST /api/v1/auth/register`)
- Login with JWT access and refresh tokens (`POST /api/v1/auth/login`)
- Refresh token rotation with a Redis blacklist (`POST /api/v1/auth/refresh`)
- Logout that revokes the refresh token (`POST /api/v1/auth/logout`)
- Current user profile (`GET` and `PATCH /api/v1/users/me`)
- Unit and integration tests for authentication and profile endpoints

### Changed

- Specification translated to English; added superadmin permissions, organizations API, platform
  administration, hashed invitation tokens, ownership defined by membership role

### Fixed

- Docker Compose setup for local development
- Docker image name is lowercased so the build workflow can push to GHCR

### Security

- Passwords are hashed with bcrypt
- Login does not reveal whether the email or the password was wrong
- A used refresh token cannot be replayed (atomic `SET NX EX`)

## [0.1.0] - 2026-08-10'

### Added

- Docker Compose setup (api, worker, PostgreSQL, Redis)
- CI pipeline (lint + tests via GitHub Actions)
- Git workflow: `main`/`develop` protected branches, `feature/*`/`release/*`/`hotfix/*`
  conventions, PR template, CD workflow templates for staging/production

### Security

- Create SECURITY.md

## [Unreleased]

### Added

- Project scaffold: FastAPI + uv, layered structure (`api`/`services`/`repositories`/
  `models`/`schemas`/`core`/`workers`/`db`), health-check endpoint
