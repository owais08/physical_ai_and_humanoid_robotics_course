# ADR-05: Agent/Subagent Sandboxing & Kill-Switch Design

**Status**: Accepted
**Date**: 2025-12-21

## Context
Need to ensure Claude Code agents operate safely with limited permissions and emergency termination capability.

## Decision
Implement agent permission validation with scope limiting, mandatory logging, and emergency kill-switch configuration. All agents will run with `agent_kill_switch: true` and limited file system access. Use containerization for additional isolation.

## Consequences
**Pros**: Enhanced security, prevents unauthorized system access, meets constitutional safety requirements
**Cons**: More complex agent configuration, potential for false positives in permission checks
**Operational Impact**: Need to maintain permission matrices and regularly audit agent activities

## Migration/rollback notes
Can adjust permissions dynamically without system restart, kill-switch can be toggled immediately.