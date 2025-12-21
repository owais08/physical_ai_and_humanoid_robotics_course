# ADR-03: Embedding Model Attribution & Metadata Policy

**Status**: Accepted
**Date**: 2025-12-21

## Context
Need to ensure transparency about AI model usage and maintain compliance with constitutional requirements for attribution.

## Decision
All embeddings must include explicit model attribution in metadata with model name, version, and generation timestamp. Metadata schema will include: `model_name`, `model_version`, `embedding_date`, `source_document_id`.

## Consequences
**Pros**: Ensures compliance with transparency requirements, enables audit trails, supports bias detection
**Cons**: Increased storage requirements, slightly more complex indexing pipeline
**Operational Impact**: Need to maintain model registry and update attribution with each model change

## Migration/rollback notes
Existing embeddings can be updated with metadata through re-indexing process if attribution was missing.