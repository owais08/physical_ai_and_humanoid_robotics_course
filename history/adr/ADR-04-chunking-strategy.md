# ADR-04: Chunking & Indexing Strategy

**Status**: Accepted
**Date**: 2025-12-21

## Context
Need to determine optimal content chunking strategy that balances retrieval quality with computational efficiency.

## Decision
Use semantic boundary preservation with chunk size of 250-500 words as specified in constitution. Implement preprocessing to respect section breaks, paragraph boundaries, and sentence boundaries when possible. Use a custom chunking algorithm that identifies semantic boundaries using NLP techniques.

## Consequences
**Pros**: Maintains content coherence, meets constitutional requirements, good retrieval quality
**Cons**: More complex chunking algorithm, potential for irregular chunk sizes
**Operational Impact**: Need to implement chunk validation as part of CI/CD pipeline (`sp.tasks -> "chunk-validation"`)

## Migration/rollback notes
Can adjust chunking algorithm without retraining embeddings if using compatible chunk boundaries.