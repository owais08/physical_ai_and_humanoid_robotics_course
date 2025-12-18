---
id: 1
title: "Create Project Constitution"
stage: constitution
date_iso: 2025-12-19
surface: agent
model: Claude Sonnet 4.5
feature: none
branch: master
user: user
command: "/sp.constitution"
labels: ["governance", "constitution", "spec-kit-plus"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files_yaml:
  - ".specify/memory/constitution.md"
  - "history/prompts/constitution/1-create-project-constitution.constitution.prompt.md"
tests_yaml: []
outcome: "Successfully created comprehensive constitution file for Physical AI & Humanoid Robotics project"
evaluation: "Constitution includes all required sections: licensing, development workflow, safety requirements, privacy policies, agent governance, RAG governance, contribution guidelines, CI/CD governance, localization workflow, personalization system, data governance, and Spec-Kit Plus integration guide"
---

# Prompt History Record

## Summary
Constitution file created for "Physical AI & Humanoid Robotics — Unified Book + RAG Chatbot" project.

## Original Prompt
You are a professional technical writer + project governance engineer. Produce a comprehensive "sp.constitution" file for a textbook project named:
"Physical AI & Humanoid Robotics — Unified Book + RAG Chatbot", which will be authored with Claude Code and Spec-Kit Plus, built with Docusaurus + Context7, and deployed to GitHub Pages. The project also integrates: Spec-Kit Plus files (sp.specify, sp.plan, sp.tasks, sp.implement), Claude Code subagents and agent skills, OpenAI Agents/ChatKit SDKs, FastAPI, Neon Serverless Postgres, Qdrant Cloud (free tier), and Better-Auth for authentication.

Output requirements:
- Produce a Markdown document titled "Constitution — Project Governance & Rules" that is suitable to store as `sp.constitution`.
- Include clear sections (use H1 for main title and H2/H3 for sub-sections) and a short table of contents at top.
- Content must be machine-actionable and human-readable: include explicit rules, templates, flags, and automated enforcement points that Spec-Kit Plus / Claude Code can reference.
- Every policy must include: purpose, scope, responsible role(s), enforcement mechanism (how it will be checked automatically if possible), and remediation steps.
- Add concrete defaults for items the project needs but might not have specified: licenses, branching model, CI checks, code standards, accessibility level, data protection defaults, and retention periods. Use these defaults unless another value is supplied later; label them as "DEFAULT — changeable".
- Provide safety and legality rules for working with physical robotics (safety warnings, liability, required sign-off for labs).
- Provide clear privacy rules for collecting user background at signup (what to collect, storage, encryption, deletion, consent).
- Provide agent / subagent governance: permissions, scope-limiting, sandboxing, logging, and emergency kill-switch policy.
- Provide RAG-specific governance: chunking, embedding model attribution, citation policy, fallback behavior if no match, user-selected-text-only Q&A flow and privacy handling for selected text.
- Include contribution rules: code of conduct (Contributor Covenant summary), PR review policy, commit message standard, required labels, issue templates, and required reviewers for critical changes.
- Include CI/CD & release governance: tests required, security scanning, secrets management, release tagging, GitHub Pages deploy process, and rollback procedure.
- Include localization workflow for Urdu translation: automated machine translation + human review, versioning, UI toggle spec for chapter-level translation feature.
- Include personalization workflow: how the signup hardware/software background maps to content personalization, what is stored in Neon, and how personalization toggles in chapters work (and privacy opt-outs).
- Provide data governance for Neon + Qdrant: encryption in transit/at-rest defaults (DEFAULT — TLS and AES-256), retention period, backups, and access control lists (ACLs).
- Provide a short "Spec-Kit Plus integration guide" section that maps constitution rules to how sp.specify, sp.plan, sp.tasks, sp.implement should reference them (e.g., validation checks, gating tasks).
- Add a small YAML excerpt (or JSON) snippet with machine-readable policy keys (for automated checks) such as `license:`, `code_license:`, `ci_checks:`, `security_scan:`, `privacy_retention_days:`, `agent_kill_switch:`, `required_reviewers:`, `translation_workflow:` — so Spec-Kit Plus can parse it.
- Keep the document between ~800 and 2500 words, well-structured, and action-oriented.

DEFAULT choices to use if unspecified:
- Textbook content license: Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0) — label DEFAULT.
- Code license: MIT — label DEFAULT.
- Branching: `main` (protected), `develop` for integration, `feature/*` branches for work.
- CI checks (required): lint, unit tests, build, docs build, accessibility (axe), dependency scan, secret scan.
- Retention period for user profile/background data: 365 days DEFAULT (user may request deletion sooner).
- Embedding model: project-level decision, but mandate explicit model attribution in metadata.
- Accessibility target: WCAG 2.1 AA minimum.

Begin by emitting a short table of contents and then each required section. For every enforcement mechanism mention a recommended GitHub Action, Claude Code check, or Spec-Kit Plus task name (example: `sp.tasks -> "security-scan"`). Where appropriate, include templates (PR checklist, release checklist), and give an example machine-readable YAML at the end.

Now generate the `sp.constitution` Markdown document.

## Response
Constitution file created with all required sections including:
- Project overview and core principles
- Licensing and intellectual property policies
- Development workflow and branching model
- Safety and legal requirements for physical robotics
- Privacy and data protection policies
- Agent and subagent governance
- RAG system governance
- Contribution guidelines
- CI/CD and release governance
- Localization workflow for Urdu translation
- Personalization system specifications
- Data governance for Neon and Qdrant
- Spec-Kit Plus integration guide
- Machine-readable YAML configuration
- Governance and amendment procedures

The constitution includes all required policy elements with purpose, scope, responsible roles, enforcement mechanisms, and remediation steps. All DEFAULT values were properly applied as specified in the requirements.