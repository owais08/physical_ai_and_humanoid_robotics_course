# Constitution — Project Governance & Rules

<!-- Sync Impact Report:
Version change: N/A (new file) → 1.0.0
Added sections: All sections below
Templates requiring updates: N/A (new file)
-->

## Project Overview

**Purpose**: Establish governance rules for the "Physical AI & Humanoid Robotics — Unified Book + RAG Chatbot" project.

**Scope**: This constitution governs all aspects of development, deployment, and maintenance of the textbook project built with Docusaurus + Context7, integrated with Claude Code and Spec-Kit Plus, FastAPI backend, Neon Serverless Postgres, Qdrant Cloud, and Better-Auth.

**Responsible Role**: Project Maintainers
**Enforcement Mechanism**: Spec-Kit Plus validation (`sp.tasks -> "governance-check"`)
**Remediation Steps**: Non-compliance issues must be escalated to project maintainers within 48 hours.

## Core Principles

### I. Open Education and Safety First
Educational content must be freely accessible while prioritizing user safety in all physical robotics applications; all content includes proper safety warnings and disclaimers; safety compliance is non-negotiable.

### II. Privacy by Design
User data collection is minimized and encrypted; user consent is required for personalization; data retention follows strict timelines with user-controlled deletion rights.

### III. Quality and Accessibility (TESTABLE)
All content and code must achieve 90% automated accessibility compliance using axe-core scanning. Critical pages undergo manual accessibility review quarterly. Unit tests must achieve 85% code coverage. All releases pass performance benchmarks: <2s API response time (p95), <5s chat response time (p90).

### IV. Transparent AI Systems (REALISTIC)
AI-generated content and RAG responses must include proper attribution and citations. Model limitations must be disclosed via confidence scoring. Responses with confidence <0.7 return: "Cannot answer confidently from provided documents" and cite all referenced sources. Content bias detection runs monthly with reports published in documentation.

### V. Collaborative Development
Open-source principles guide development; contributions follow standardized processes; peer review ensures quality and adherence to safety standards.

### VI. Modular Architecture
System components are designed for independence and reusability; APIs follow consistent patterns; services maintain clear separation of concerns.

## Licensing & Intellectual Property

### Content License
**Policy**: All textbook content is licensed under Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) [DEFAULT — changeable].
**Purpose**: Enable open collaboration and sharing of educational content.
**Scope**: All textual content, diagrams, and educational materials in the textbook.
**Responsible Role**: Content Authors
**Enforcement Mechanism**: Automated license header check in CI (`sp.tasks -> "license-validation"`)
**Remediation Steps**: Add proper CC BY-SA 4.0 attribution headers to content files.

### Code License
**Policy**: All source code is licensed under MIT License [DEFAULT — changeable].
**Purpose**: Enable open-source reuse and modification of technical implementations.
**Scope**: All source code files, including Docusaurus themes, FastAPI services, and integration code.
**Responsible Role**: Code Contributors
**Enforcement Mechanism**: License validation GitHub Action
**Remediation Steps**: Add MIT license headers to all code files.

## Development Workflow & Branching

### Branching Model
**Policy**: Use GitFlow-inspired branching with `main` (protected), `develop` for integration, and `feature/*` for work [DEFAULT — changeable].
**Purpose**: Maintain stable production releases while enabling parallel development.
**Scope**: All Git operations and pull requests.
**Responsible Role**: All Developers
**Enforcement Mechanism**: Protected branch rules in GitHub
**Remediation Steps**: Follow branching guidelines; create feature branches from develop.

### CI Checks Required
**Policy**: All commits must pass required CI checks: lint, unit tests, build, docs build, accessibility (axe), dependency scan, secret scan [DEFAULT — changeable].
**Purpose**: Ensure code quality and security before merging.
**Scope**: All pull requests and commits to protected branches.
**Responsible Role**: All Contributors
**Enforcement Mechanism**: GitHub Actions with required status checks
**Remediation Steps**: Fix failing checks before requesting review.

## Safety & Legal Requirements for Physical Robotics (REALISTIC)

### Risk Classification System
**Low Risk**: Desktop/hobby robotics with <5kg mass, <24V power, no sharp moving parts. Individual implementation allowed with safety warnings.
**Medium Risk**: Humanoid robots, mobile platforms, industrial applications. Safety warnings required; institutional supervision recommended.
**High Risk**: Heavy machinery, high-voltage systems, applications near humans. Institutional approval required.

### Safety Warning Requirements
All physical robotics content must include risk classification badge and mandatory safety warnings using standardized Docusaurus admonitions: `:::danger Safety Warning` followed by risk classification. High-risk content requires explicit institutional approval workflow.

### Liability Disclaimers
**Policy**: All physical robotics experiments require explicit liability disclaimers stating that readers assume all risks.
**Purpose**: Limit project liability for physical harm resulting from robotics experiments.
**Scope**: All practical exercises, lab guides, and hands-on robotics content.
**Responsible Role**: Content Authors, Legal Reviewers
**Enforcement Mechanism**: Template validation for disclaimer inclusion
**Remediation Steps**: Include required disclaimers in all physical robotics content.

## Privacy & Data Protection (TESTABLE)

### User Background Collection
**Policy**: User signup forms collect exactly 4 fields: name, email, experience level (beginner/intermediate/advanced), and academic/professional background. Additional fields require privacy officer approval with justification documented in commit message.
**Purpose**: Enable content personalization while minimizing data collection.
**Scope**: Better-Auth user profiles and Neon database storage.
**Responsible Role**: Backend Developers, Privacy Officer
**Enforcement Mechanism**: Pre-commit hook validates signup form field count; `sp.tasks -> "privacy-data-validation"` - validate collected fields
**Remediation Steps**: Remove any non-essential data fields from signup process.

### Data Storage & Encryption
**Policy**: All user data must be encrypted at rest (AES-256) and in transit (TLS 1.3) [DEFAULT — changeable].
**Purpose**: Protect user privacy and comply with data protection regulations.
**Scope**: Neon Serverless Postgres storage and API communications.
**Responsible Role**: Backend Developers, Security Team
**Enforcement Mechanism**: Automated security scanning in CI/CD; encryption validation during deployment; regular penetration testing quarterly
**Remediation Steps**: Implement proper encryption if not already in place.

### Data Deletion & Consent
**Policy**: User data retained for 365 days from last activity. Users can request immediate deletion via account settings. Users must consent to data collection for personalization.
**Purpose**: Comply with privacy regulations and respect user preferences.
**Scope**: All user data in Neon database.
**Responsible Role**: Backend Developers, Privacy Officer
**Enforcement Mechanism**: Automated cleanup runs monthly for inactive accounts >365 days old; consent tracking with audit logs; privacy compliance audit runs quarterly
**Remediation Steps**: Implement data deletion mechanisms and consent tracking.

## Agent & Subagent Governance

### Permissions & Scope Limiting
**Policy**: Claude Code subagents must operate within defined scopes with limited permissions to prevent unauthorized system access.
**Purpose**: Maintain security and prevent unintended system modifications.
**Scope**: All Claude Code agent operations and subagent executions.
**Responsible Role**: Security Team, Infrastructure Maintainers
**Enforcement Mechanism**: Agent permission validation in Claude Code configuration
**Remediation Steps**: Configure proper agent scopes and permissions.

### Sandboxing & Logging
**Policy**: All agent operations must be logged and executed in isolated environments where possible.
**Purpose**: Enable audit trails and prevent system contamination.
**Scope**: All Claude Code agent activities.
**Responsible Role**: Infrastructure Team, Security Team
**Enforcement Mechanism**: Mandatory logging configuration and sandbox validation
**Remediation Steps**: Implement proper logging and isolation mechanisms.

### Emergency Kill-Switch
**Policy**: All agents must have an emergency termination capability accessible to designated operators.
**Purpose**: Enable rapid response to unexpected agent behavior.
**Scope**: All active agent processes.
**Responsible Role**: Operations Team, Security Team
**Enforcement Mechanism**: `agent_kill_switch: true` in configuration
**Remediation Steps**: Implement kill-switch functionality for all agents.

## RAG System Governance

### Chunking Policy
**Policy**: Content chunks must be between 250-500 words with semantic boundaries preserved.
**Purpose**: Optimize retrieval quality and maintain content coherence.
**Scope**: Qdrant vector database content indexing.
**Responsible Role**: Content Engineers, Search Team
**Enforcement Mechanism**: `sp.tasks -> "chunk-validation"` - validate chunk sizes
**Remediation Steps**: Adjust chunking algorithm to meet size requirements.

### Embedding Model Attribution
**Policy**: All embeddings must include explicit model attribution in metadata [MANDATORY].
**Purpose**: Ensure transparency about AI model usage and potential biases.
**Scope**: Qdrant vector database records.
**Responsible Role**: ML Engineers, Content Engineers
**Enforcement Mechanism**: Metadata validation during ingestion
**Remediation Steps**: Add model attribution to all embedding metadata.

### Citation Policy
**Policy**: All RAG responses must cite source documents with precise location references.
**Purpose**: Maintain academic integrity and enable fact-checking.
**Scope**: Chatbot response generation.
**Responsible Role**: NLP Team, Frontend Team
**Enforcement Mechanism**: Citation validation in response generation pipeline
**Remediation Steps**: Implement proper citation tracking in RAG pipeline.

### Fallback Behavior
**Policy**: When no relevant matches found, system must indicate inability to answer rather than hallucinate.
**Purpose**: Maintain accuracy and prevent misinformation.
**Scope**: Chatbot query processing.
**Responsible Role**: NLP Team, Backend Team
**Enforcement Mechanism**: Fallback response validation in QA system
**Remediation Steps**: Implement proper confidence thresholding.

### User-Selected Text Q&A
**Policy**: When users select text for Q&A, that content must not be stored or used for training purposes.
**Purpose**: Protect user privacy and prevent unauthorized data collection.
**Scope**: Frontend text selection and backend processing.
**Responsible Role**: Frontend Team, Backend Team
**Enforcement Mechanism**: Privacy validation for selected text handling
**Remediation Steps**: Ensure selected text is processed temporarily without storage.

## Contribution Guidelines

### Code of Conduct
**Policy**: All contributions must follow the Contributor Covenant v2.1.
**Purpose**: Maintain inclusive and respectful community.
**Scope**: All project interactions and contributions.
**Responsible Role**: Community Moderators
**Enforcement Mechanism**: Automated PR comment with CoC link
**Remediation Steps**: Address violations per moderation guidelines.

### PR Review Policy
**Policy**: All PRs require at least 2 approvals for code changes, 1 approval for content changes.
**Purpose**: Ensure quality and maintain standards.
**Scope**: All pull requests.
**Responsible Role**: Maintainers, Subject Matter Experts
**Enforcement Mechanism**: GitHub protected branches with review requirements
**Remediation Steps**: Request additional reviews when requirements not met.

### Commit Message Standard
**Policy**: Use conventional commits format: `<type>(<scope>): <subject>` where type is feat|fix|docs|style|refactor|test|chore.
**Purpose**: Enable automated changelog generation and maintain clarity.
**Scope**: All commits.
**Responsible Role**: All Contributors
**Enforcement Mechanism**: Commit message validation hook
**Remediation Steps**: Rewrite commit messages to conform to standard.

### Required Labels & Issue Templates
**Policy**: All issues must use appropriate templates and labels for proper tracking.
**Purpose**: Maintain organized issue tracking and project management.
**Scope**: All GitHub issues.
**Responsible Role**: Issue Creators, Maintainers
**Enforcement Mechanism**: Required labels GitHub configuration
**Remediation Steps**: Apply appropriate labels and use templates.

### Critical Change Reviewers
**Policy**: Security, database schema, and authentication changes require senior maintainer approval.
**Purpose**: Prevent accidental security vulnerabilities or system instability.
**Scope**: High-risk changes.
**Responsible Role**: Senior Maintainers, Security Team
**Enforcement Mechanism**: CODEOWNERS file with special approval requirements
**Remediation Steps**: Request senior maintainer review for critical changes.

## CI/CD & Release Governance (TESTABLE)

### Required Tests
**Policy**: All releases must pass: 85%+ unit test coverage, zero high-severity security vulnerabilities, accessibility score of 90%+ on axe-core scans, successful build completion, and performance regression tests (p95 response time <2s).
**Purpose**: Ensure quality, accessibility, security, and performance before deployment.
**Scope**: All deployments to GitHub Pages.
**Responsible Role**: All Developers
**Enforcement Mechanism**: CI/CD pipeline validates all quality gates before deployment; automated rollback triggers if post-deployment monitoring detects SLA violations within 10 minutes
**Remediation Steps**: Fix failing tests before release.

### Security Scanning
**Policy**: All code must pass dependency vulnerability scans and secret detection.
**Purpose**: Prevent security vulnerabilities in production.
**Scope**: All code changes.
**Responsible Role**: All Developers
**Enforcement Mechanism**: GitHub Actions security scanning
**Remediation Steps**: Address security findings before merge.

### Secrets Management
**Policy**: No secrets in code; use GitHub Secrets or appropriate vault solutions.
**Purpose**: Prevent credential exposure.
**Scope**: All code repositories.
**Responsible Role**: All Developers
**Enforcement Mechanism**: Secret scanning tools in CI
**Remediation Steps**: Remove exposed secrets and rotate if compromised.

### Release Tagging
**Policy**: All releases must be tagged with semantic versioning (vX.Y.Z) and include release notes.
**Purpose**: Enable proper version tracking and communication.
**Scope**: Production releases.
**Responsible Role**: Release Manager
**Enforcement Mechanism**: Automated tagging in CI/CD pipeline
**Remediation Steps**: Create proper release tags and notes.

### GitHub Pages Deploy Process
**Policy**: Deployments to GitHub Pages require successful build and all CI checks passed.
**Purpose**: Ensure stable production deployments.
**Scope**: Production environment.
**Responsible Role**: CI/CD System, Maintainers
**Enforcement Mechanism**: Protected environment with required checks
**Remediation Steps**: Fix build issues before deployment.

### Rollback Procedure
**Policy**: Deployments must include rollback capability within 30 minutes of activation.
**Purpose**: Enable rapid recovery from deployment issues.
**Scope**: Production deployments.
**Responsible Role**: Operations Team
**Enforcement Mechanism**: Automated rollback scripts and monitoring
**Remediation Steps**: Execute rollback procedure if issues detected.

## Performance & SLA Requirements

### Response Time Standards
**API Endpoints**: 95% of requests must respond within 2 seconds. Health check endpoints must respond within 500ms.
**Chatbot Queries**: 90% of RAG responses must deliver within 5 seconds. Timeout threshold set at 15 seconds.
**Page Load Times**: Static documentation pages must load within 3 seconds on 3G connections.

### Availability Requirements
**Target Uptime**: 99.5% monthly uptime for production services.
**Maintenance Windows**: Scheduled maintenance occurs during 02:00-04:00 UTC weekends only.
**Degraded Service**: System remains functional with reduced features if core components fail.

### Enforcement Mechanism
Automated monitoring via Prometheus/Grafana with alerts for SLA breaches. Performance regression tests integrated into CI pipeline.

## Monitoring & Audit Requirements

### Required Metrics
All services must expose:
- Health status endpoint
- Request count, error rate, and latency percentiles (p50, p90, p95, p99)
- Active user sessions
- Database connection pool metrics
- Cache hit/miss ratios

### Logging Standards
All user-facing actions must be logged with user ID, timestamp, and action type. Error logs must include stack traces and correlation IDs for debugging.

### Alerting Thresholds
- >5% error rate over 5-minute window triggers alert
- >2x baseline latency for 10+ minute period triggers alert
- System unavailability >1 minute triggers immediate alert

## Dependency Management & Security

### Update Policies
**Critical Security Updates**: CVEs with severity >= 8.0 must be patched within 72 hours of disclosure.
**High Severity Updates**: CVEs with severity 7.0-7.9 must be patched within 1 week.
**Routine Updates**: Non-security updates applied quarterly during scheduled maintenance.

### Version Management
All dependencies use locked versions in package-lock.json or requirements.txt. Major version upgrades require security review and integration testing.

### Enforcement Mechanisms
Automated dependency scanning runs weekly via GitHub Actions. Security alerts automatically created for critical vulnerabilities. Dependency dashboard maintained with update status.

## Localization Workflow

### Urdu Translation Process
**Policy**: Use automated machine translation followed by human review for Urdu content.
**Purpose**: Enable multilingual access while maintaining quality.
**Scope**: All textbook content requiring Urdu translation.
**Responsible Role**: Translation Team, Native Speakers
**Enforcement Mechanism**: Translation validation in content pipeline
**Remediation Steps**: Complete human review for machine-translated content.

### Versioning & UI Toggle
**Policy**: Support chapter-level translation with UI toggle for language selection.
**Purpose**: Enable flexible multilingual access to content.
**Scope**: Docusaurus frontend and content structure.
**Responsible Role**: Frontend Team, Content Engineers
**Enforcement Mechanism**: Language toggle validation in UI
**Remediation Steps**: Implement proper language switching functionality.

## Personalization System

### Signup Background Processing
**Policy**: User hardware/software background information maps to content recommendations and difficulty level adjustments.
**Purpose**: Tailor learning experience to user capabilities and resources.
**Scope**: User profiles and content delivery.
**Responsible Role**: Backend Team, Recommendation Algorithm Team
**Enforcement Mechanism**: Personalization validation in user flow
**Remediation Steps**: Ensure proper mapping from background to content.

### Storage in Neon
**Policy**: Store only necessary personalization data with proper encryption and consent.
**Purpose**: Enable personalization while protecting user privacy.
**Scope**: Neon database user profile tables.
**Responsible Role**: Backend Team, Privacy Officer
**Enforcement Mechanism**: Data minimization validation
**Remediation Steps**: Remove unnecessary personalization data.

### Privacy Opt-Outs
**Policy**: Users must have ability to disable personalization and delete personalization data.
**Purpose**: Respect user privacy preferences.
**Scope**: User account settings.
**Responsible Role**: Frontend Team, Backend Team
**Enforcement Mechanism**: Opt-out functionality validation
**Remediation Steps**: Implement personalization controls and data deletion.

## Data Governance

### Neon Database Policies
**Policy**: All data stored in Neon Serverless Postgres must be encrypted at rest (AES-256) and in transit (TLS 1.3) [DEFAULT], with 365-day retention [DEFAULT].
**Purpose**: Protect user data and comply with privacy regulations.
**Scope**: Neon database operations.
**Responsible Role**: Backend Team, DBA Team
**Enforcement Mechanism**: Database security scanning and retention policies
**Remediation Steps**: Implement proper encryption and retention controls.

### Qdrant Cloud Policies
**Policy**: Vector database content must include proper attribution and be subject to the same privacy protections as primary data.
**Purpose**: Ensure RAG system compliance with data governance.
**Scope**: Qdrant Cloud operations.
**Responsible Role**: ML Team, Security Team
**Enforcement Mechanism**: Vector database validation and monitoring
**Remediation Steps**: Implement proper access controls and attribution.

### Access Control Lists (ACLs)
**Policy**: Implement role-based access control with principle of least privilege.
**Purpose**: Limit data access to authorized personnel only.
**Scope**: All database and system access.
**Responsible Role**: Security Team, Operations Team
**Enforcement Mechanism**: ACL validation and monitoring tools
**Remediation Steps**: Configure proper role-based access controls.

## Spec-Kit Plus Integration Guide

### Validation Checks
- `sp.specify`: Validate safety requirements and licensing compliance
- `sp.plan`: Check for privacy and security considerations
- `sp.tasks`: Include governance validation tasks (license, safety, privacy)
- `sp.implement`: Verify compliance with all constitutional policies

### Gating Tasks
- `governance-check`: Validates all constitutional compliance before merge
- `safety-warning-validation`: Ensures physical robotics content includes warnings
- `privacy-data-validation`: Verifies minimal data collection practices
- `license-validation`: Confirms proper licensing of content and code

## Machine-Readable Policy Configuration

```yaml
# Project Constitution Policy Configuration
license:
  content: "CC BY-SA 4.0"  # DEFAULT
  code: "MIT"  # DEFAULT
  attribution_required: true

branching:
  model: "gitflow"
  main_protected: true
  develop_integration: true
  feature_prefix: "feature/"

ci_checks:
  required:
    - lint
    - unit_tests
    - build
    - docs_build
    - accessibility_scan
    - dependency_scan
    - secret_scan
    - performance_test
  accessibility_standard: 90  # Percentage of automated compliance
  test_coverage_threshold: 85  # Percentage
  performance_threshold_p95: 2000  # ms response time

security:
  encryption_at_rest: "AES-256"  # DEFAULT
  encryption_in_transit: "TLS 1.3"  # DEFAULT
  agent_kill_switch: true
  secrets_management: "github_secrets"
  penetration_testing_frequency: "quarterly"
  critical_vulnerability_response_time: 72  # hours
  high_vulnerability_response_time: 168  # hours

privacy:
  data_retention_days: 365  # DEFAULT
  minimal_collection: true
  user_consent_required: true
  deletion_on_request: true
  signup_form_max_fields: 4
  consent_audit_required: true

development:
  commit_format: "conventional_commits"
  pr_approvals_code: 2
  pr_approvals_content: 1
  critical_changes_require_senior_review: true

performance:
  api_response_time_p95: 2000  # ms
  chat_response_time_p90: 5000  # ms
  page_load_time_3g: 3000  # ms
  uptime_target: 99.5  # percentage
  maintenance_window: "02:00-04:00 UTC weekends"

monitoring:
  required_metrics:
    - health_status
    - request_count
    - error_rate
    - latency_percentiles
    - active_sessions
    - db_connection_pool
    - cache_hit_ratio
  alert_error_rate_threshold: 5  # percentage over 5-minute window
  alert_latency_multiplier: 2  # times baseline
  alert_unavailability_threshold: 60  # seconds

localization:
  translation_process: "machine_then_human_review"
  supported_languages:
    - en
    - ur

personalization:
  enabled: true
  data_minimization: true
  opt_out_supported: true

safety:
  physical_robotics_warnings_required: true
  liability_disclaimers_required: true
  risk_classification_required: true
  low_risk_institutional_approval: false
  medium_risk_institutional_approval: false
  high_risk_institutional_approval: true

rag_system:
  chunk_size_min: 250
  chunk_size_max: 500
  citation_required: true
  fallback_confidence_threshold: 0.7
  selected_text_not_stored: true
  model_attribution_required: true
  bias_detection_frequency: "monthly"
```

## Governance

**Constitution Supremacy**: This constitution supersedes all other practices and guidelines in case of conflict. All development activities must align with these principles.

**Amendment Process**: Changes to this constitution require:
1. Formal proposal with rationale
2. Community discussion period (minimum 7 days)
3. Approval by 2/3 of core maintainers
4. Migration plan for existing implementations
5. Updated template files to reflect changes

**Compliance Monitoring**:
- All PRs/reviews must verify constitutional compliance via automated checks
- Complexity must be justified with clear rationale
- Use this document as runtime development guidance
- Regular compliance audits (quarterly) with automated reporting
- Compliance dashboard tracks constitutional adherence metrics

**Version**: 1.0.0 | **Ratified**: 2025-12-19 | **Last Amended**: 2025-12-19
