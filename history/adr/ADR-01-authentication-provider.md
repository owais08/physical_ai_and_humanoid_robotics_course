# ADR-01: Authentication Provider Selection

**Status**: Accepted
**Date**: 2025-12-21

## Context
Need to select an authentication system that integrates well with the Docusaurus frontend and FastAPI backend while supporting user personalization requirements.

## Decision
Use Better-Auth as the authentication provider with database adapter for Neon Postgres.

## Consequences
**Pros**: Lightweight, easy integration with FastAPI, supports multiple providers, good TypeScript support
**Cons**: Less mature than Auth.js, requires custom database schema
**Operational Impact**: Requires database schema management for user sessions and profiles

## Migration/rollback notes
If migration needed, implement custom adapter to switch to alternative auth provider while maintaining user data.