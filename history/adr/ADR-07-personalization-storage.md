# ADR-07: Personalization Storage (Neon Schema) and Mapping Approach

**Status**: Accepted
**Date**: 2025-12-21

## Context
Need to design database schema for storing user preferences and mapping them to content recommendations while maintaining privacy.

## Decision
Store minimal personalization data in Neon Postgres with schema including user_id, background_info (limited to 4 fields as per constitution), preferences, and content_interactions. Map hardware/software background to content difficulty levels (beginner/intermediate/advanced). Implement data retention and deletion policies.

## Consequences
**Pros**: Complies with data minimization requirements, enables personalization, integrates with existing auth system
**Cons**: Limited personalization depth, requires careful privacy controls
**Operational Impact**: Need to implement data deletion mechanisms and consent tracking

## Migration/rollback notes
Schema changes require migration scripts, personalization algorithm can be updated independently.