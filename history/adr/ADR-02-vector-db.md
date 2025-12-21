# ADR-02: Vector Database - Qdrant Cloud Free Tier to Production Plan

**Status**: Proposed
**Date**: 2025-12-21

## Context
Need to select a vector database for RAG system that supports embedding storage, semantic search, and metadata management.

## Decision
Start with Qdrant Cloud free tier during development and testing, then migrate to paid plan for production based on usage requirements. Implement usage monitoring and budget alerts.

## Consequences
**Pros**: High-performance vector search, good metadata support, cloud-managed, supports REST and gRPC APIs
**Cons**: Cost increases with usage, potential vendor lock-in, limited free tier
**Operational Impact**: Need to monitor usage to avoid unexpected costs, implement usage tracking

## Migration/rollback notes
Migration path is straightforward since Qdrant APIs remain consistent across tiers. Rollback would involve switching to self-hosted Qdrant or alternative vector DB.