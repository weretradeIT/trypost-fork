# trypost-fork — Repository Purpose

## Core Purpose
The **trypost-fork** repository is the self-hosted, MCP-enabled fork of the open-source social-media scheduler **trypost**. It provides a Laravel backend and Vue admin UI that allow internal AI agents (Claude, Cursor, etc.) to create, schedule, and publish posts via a programmatic MCP API. All orchestration, queueing, and social-media integrations run inside this repo.

## Scope — What This Repo Owns
- Complete Laravel application code (`app/`, `routes/`, `config/`, `resources/`).
- Dockerfile and `(docker-compose not present)` that build the production container (`(container image name)`).
- CI scripts (`(scripts not present)`) for linting, testing, and image building.
- API definition (`routes/api.php`) exposing MCP endpoints used by internal agents.
- Documentation (`README.md`, `CLAUDE.md`, `AGENTS.md`) describing deployment, authentication (AuthLion SSO), and AI integration.
- Front-end asset manifest (`package.json`) for the Vue admin UI.

## Explicit Non-Goals
- It does **not** provide generic e-commerce functionality; that belongs to `shopBeaver`.
- It does **not** host the design system or UI component libraries (`ui-react`, `design-system`).
- It does **not** manage authentication itself; AuthLion SSO handles that via service bindings.
- It does **not** act as a general CMS; its domain is strictly social-media post scheduling and AI-driven content generation.

## Integrations and Data Flow
- **MCP Server**: Exposes `(MCP endpoint)` endpoints that internal agents call to create drafts (`(MCP tool name)`). Authentication is performed by AuthLion JWT validation middleware.
- **AuthLion**: Validates SSO tokens for all API requests.
- **Scheduler Workers**: Laravel Horizon queues background jobs that post to Instagram, Facebook, LinkedIn, etc., using credentials stored in the encrypted vault.
- **Vault/Secrets**: API keys for each social network are injected at container start; no secrets live in the repo.
- **Analytics**: Post-engagement metrics are sent via webhook to the `(consumer service)` service for aggregation.

## Pre-Build Boundary Check
1. Verify all social-network API keys are sourced from the vault (no `(.env not present)` entries with secrets).
2. Ensure the Dockerfile builds without copying any `(.env not present)` files; env vars must be injected at runtime.
3. Run `(install command)` and confirm no lint or test failures (`(test command)`).
4. Confirm the MCP endpoint (`(MCP endpoint)`) is listed in the MCP routing config and protected by AuthLion.
5. Check that the migration table in `AGENTS.md` accurately reflects the upstream sync schedule.

## Evidence
- `README.md` (lines 12-78) outlines the fork purpose, AI integration, and deployment process.
- `AGENTS.md` (lines 226-243) documents the repository purpose, upstream sync workflow, and branch ladder.
- `package.json` (lines 286-332) lists front-end dependencies and build scripts.
- `(docker-compose not present)` (lines 288-304) defines container layout and secret handling.
- Git state reports a large changed-paths count but contains no secret files; the audit bundle files are read-only.
- No goal/backlog or roadmap files were found.
- Page surfaces include numerous Vue pages under `resources/js/pages/`.
- Widget/component surfaces list many Vue components under `resources/js/components/`.
- No direct API/service surfaces were discovered beyond the Laravel routes.
