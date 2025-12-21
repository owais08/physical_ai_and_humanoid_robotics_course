# ADR-06: RAG QA & Citation Policy (Confidence Thresholds)

**Status**: Accepted
**Date**: 2025-12-21

## Context
Need to ensure RAG responses maintain accuracy and provide proper attribution while preventing hallucinations.

## Decision
Implement confidence threshold of 0.7 for responses. Responses below threshold return "Cannot answer confidently from provided documents" with citation policy requiring source document references. Use similarity scoring and semantic analysis for confidence assessment.

## Consequences
**Pros**: Prevents hallucinations, maintains academic integrity, meets constitutional transparency requirements
**Cons**: May return more "I don't know" responses, requires careful threshold tuning
**Operational Impact**: Need to monitor response rates and adjust thresholds based on performance

## Migration/rollback notes
Threshold can be adjusted dynamically, citation format can be modified without changing core logic.