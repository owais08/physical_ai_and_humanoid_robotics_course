# ADR-08: Localization Workflow (Machine-First + Human Review)

**Status**: Accepted
**Date**: 2025-12-21

## Context
Need to implement multilingual support for content while maintaining quality standards.

## Decision
Use automated machine translation followed by human review for Urdu content. Implement chapter-level translation with UI toggle. Store both source and translated content with version synchronization. Maintain translation memory for consistency.

## Consequences
**Pros**: Enables multilingual access, cost-effective, meets constitutional requirements
**Cons**: Requires human review process, potential for translation inconsistencies
**Operational Impact**: Need to maintain translation workflow and review queue

## Migration/rollback notes
Can adjust translation workflow without affecting core content, can temporarily disable translations if quality issues arise.