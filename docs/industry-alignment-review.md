# Industry Alignment Review

**Project:** Horizon 01 — DevSecOps Lifecycle\
**Date:** December 19, 2026\
**Review phase:** Stage 1 — Architecture and Planning\
**Review outcome:** Conditional acceptance

## 1. Purpose

This review evaluates the proposed Horizon 01 architecture against established industry standards, frameworks and professional engineering practices.

The objectives are to:

- Identify alignment with established engineering guidance.
- Identify architectural omissions and weaknesses.
- Evaluate deliberate adaptations to project constraints.
- Establish necessary architectural refinements.
- Prevent unnecessary architectural complexity.
- Strengthen the professional relevance of the project.

This review does not constitute a formal compliance assessment, certification or independent security audit.

## 2. Review Methodology

The review evaluates accepted architectural decisions against applicable industry guidance.

Architectural findings are classified as follows:

| Classification | Definition |
|---|---|
| Aligned | Architectural intent is consistent with applicable industry guidance. |
| Proportionate adaptation | Architectural intent satisfies foundational objectives while deliberately adapting implementation to project constraints. |
| Refinement required | Architectural intent requires additional clarification, governance or validation. |
| Deferred | A capability is deliberately excluded from current scope. |

Architectural alignment establishes consistency of design intent. Implementation alignment requires subsequent verification and operational evidence.

## 3. Industry Reference Frameworks

### 3.1 NIST Secure Software Development Framework

**Reference:** NIST SP 800-218 — Secure Software Development Framework (SSDF).

**Applicability:**

- Secure development environments.
- Protection of software components and artifacts.
- Secure software production.
- Vulnerability identification and response.
- Security governance throughout the development lifecycle.

**Official reference:** https://csrc.nist.gov/pubs/sp/800/218/final

### 3.2 NIST Software Supply Chain Security

**Reference:** NIST SP 800-204D — Strategies for the Integration of Software Supply Chain Security in DevSecOps CI/CD Pipelines.

**Applicability:**

- CI/CD pipeline security.
- Artifact integrity.
- Build provenance.
- Software supply chain trust.
- Automated security validation.
- Deployment authorization.

**Official reference:** https://csrc.nist.gov/pubs/sp/800/204/d/final

### 3.3 OWASP Software Assurance Maturity Model

**Reference:** OWASP SAMM.

**Applicability:**

- Security governance.
- Secure architecture.
- Threat assessment.
- Security verification.
- Secure deployment.
- Operational security and incident management.

**Official reference:** https://owaspsamm.org/

### 3.4 OWASP DevSecOps Guidance

**Applicability:**

- Integration of security throughout CI/CD.
- Source code security assessment.
- Dependency vulnerability assessment.
- Secret detection.
- Container security.
- Infrastructure and deployment security.

**Official reference:** https://owasp.org/www-project-devsecops-guideline/

### 3.5 Supply-chain Levels for Software Artifacts

**Reference:** SLSA.

**Applicability:**

- Artifact provenance.
- Build integrity.
- Trusted build environments.
- Artifact verification.
- Software supply chain risk reduction.

The proposed architecture provides a candidate foundation for evaluating applicable SLSA Build Level 2 requirements.

No SLSA level shall be claimed without verification of all applicable requirements.

**Official reference:** https://slsa.dev/spec/v1.2/

### 3.6 OpenGitOps Principles

**Applicability:**

- Declarative desired state.
- Versioned and immutable desired-state definitions.
- Automatically pulled desired state.
- Continuous reconciliation.

The architecture shall initially be described as GitOps-inspired.

Full alignment shall require implementation evidence demonstrating the applicable OpenGitOps principles.

**Official reference:** https://opengitops.dev/

### 3.7 DORA Software Delivery Performance

**Applicability:**

- Deployment frequency.
- Change lead time.
- Change failure rate.
- Failed deployment recovery time.
- Deployment rework rate.
- Evidence-driven continuous improvement.

Measurements shall reflect actual project activity and acknowledge limitations associated with sample size and the simulated operational environment.

**Official reference:** https://dora.dev/

### 3.8 Google Site Reliability Engineering

**Applicability:**

- Service Level Indicators.
- Service Level Objectives.
- Operational monitoring.
- Incident response.
- Reliability measurement.
- The four golden signals: latency, traffic, errors and saturation.

**Official reference:** https://sre.google/

### 3.9 CIS Benchmarks

**Applicability:**

- Container runtime security.
- Docker configuration.
- Least-privilege execution.
- Network exposure.
- Applicable Linux security configuration.

Benchmark recommendations shall be evaluated for applicability to the local execution environment.

**Official reference:** https://www.cisecurity.org/cis-benchmarks

## 4. Architectural Alignment Assessment

| ADR | Architectural decision | Classification |
|---|---|---|
| ADR-001 | Existing application workload | Aligned |
| ADR-002 | Dedicated public repository | Refinement required |
| ADR-003 | Local execution environment | Proportionate adaptation |
| ADR-004 | Environment-specific delivery strategy | Aligned |
| ADR-005 | Immutable artifact promotion | Aligned |
| ADR-006 | Automated application rollback | Aligned |
| ADR-007 | Logical environment isolation | Proportionate adaptation |
| ADR-008 | Foundational observability | Refinement required |
| ADR-009 | Integrated security and acceptance policy | Aligned |
| ADR-010 | Externalized configuration and secrets | Aligned |
| ADR-011 | Operational maintenance and continuous improvement | Refinement required |
| ADR-012 | Comprehensive lifecycle validation | Aligned |
| ADR-013 | Docker and Docker Compose | Aligned |
| ADR-014 | GitHub Actions | Aligned |
| ADR-015 | Docker Hub | Aligned |
| ADR-016 | Pull-based deployment execution | Refinement required |
| ADR-017 | Git-authoritative desired state | Aligned |
| ADR-018 | Failed desired-state suppression | Refinement required |
| ADR-019 | Ansible deployment automation | Refinement required |
| ADR-020 | systemd reconciliation scheduling | Proportionate adaptation |
| ADR-021 | Shared observability infrastructure | Proportionate adaptation |
| ADR-022 | Native structured logging | Proportionate adaptation |
| ADR-023 | Security validation toolchain | Aligned |
| ADR-024 | Software supply chain security | Refinement required |
| ADR-025 | PostgreSQL lifecycle management | Aligned |
| ADR-026 | Testing and verification toolchain | Aligned |
| ADR-027 | Single-repository organization | Aligned |
| ADR-028 | Architectural proportionality and scope control | Aligned |

Classifications represent the architectural assessment prior to incorporation of Architectural Addendum 001.

An aligned classification does not establish verified implementation compliance.

## 5. Principal Alignment Findings

### 5.1 Continuous Integration and Delivery

**Relevant decisions:** ADR-004, ADR-005, ADR-013, ADR-014, ADR-015.

The proposed architecture establishes:

- Automated integration and validation.
- Immutable application artifacts.
- Controlled environment promotion.
- Explicit production authorization.
- Reproducible deployment infrastructure.

These architectural choices are consistent with established continuous integration and continuous delivery practices.

Implementation must demonstrate that mandatory validation cannot be bypassed through normal release procedures.

### 5.2 Secure Software Development

**Relevant decisions:** ADR-009, ADR-010, ADR-012, ADR-023.

The proposed architecture incorporates:

- Automated security validation.
- Vulnerability acceptance criteria.
- Secret detection.
- Externalized configuration.
- Least-privilege execution.
- Periodic vulnerability reassessment.

These decisions are consistent with the intent of NIST SSDF and applicable OWASP guidance.

Implementation must establish effective security gates, documented exception handling and traceable validation evidence.

### 5.3 Software Supply Chain Security

**Relevant decisions:** ADR-005, ADR-014, ADR-015, ADR-024.

The architecture incorporates:

- Immutable artifact identification.
- Software Bills of Materials.
- Build provenance.
- Cryptographic artifact signing.
- Pre-deployment artifact verification.
- Immutable third-party workflow dependencies.

These capabilities establish a foundation for software supply chain integrity.

Additional clarification is required to ensure verification establishes trusted origin and authorization rather than merely confirming the existence of a valid signature.

### 5.4 Declarative Deployment and Reconciliation

**Relevant decisions:** ADR-016, ADR-017, ADR-018, ADR-019, ADR-020.

The architecture establishes:

- Git-authoritative desired state.
- Pull-based deployment execution.
- Automated reconciliation.
- Immutable artifact references.
- Failed-state suppression.

These decisions align with the intent of declarative deployment and applicable OpenGitOps principles.

Additional requirements are necessary to establish trusted execution boundaries, interruption recovery, idempotence and continued visibility of unresolved desired-state discrepancies.

### 5.5 Reliability and Recovery

**Relevant decisions:** ADR-006, ADR-007, ADR-011, ADR-018, ADR-025.

The architecture establishes:

- Automated application rollback.
- Post-recovery validation.
- Logical environment isolation.
- Independent database recovery.
- Controlled incident exercises.
- Operational maintenance.

These capabilities support foundational reliability engineering.

Additional clarification is required regarding measurable service reliability and recovery objectives.

### 5.6 Observability

**Relevant decisions:** ADR-008, ADR-021, ADR-022.

The architecture establishes:

- Application and infrastructure metrics.
- Structured logging.
- Operational dashboards.
- Availability and error alerting.
- Independent observability lifecycle management.

These decisions support foundational operational visibility.

Additional requirements are necessary to establish meaningful Service Level Indicators, Service Level Objectives and measurable recovery expectations.

### 5.7 Engineering Performance and Improvement

**Relevant decisions:** ADR-011, ADR-012, ADR-026, ADR-028.

The architecture establishes operational maintenance, controlled testing and evidence-driven improvement.

Additional requirements are necessary to define and collect applicable DORA software delivery performance measurements.

Measurements must remain grounded in actual project activity.

## 6. Proportionate Architectural Adaptations

### 6.1 Local Single-Host Infrastructure

The project deliberately operates within a local execution environment.

This adaptation limits infrastructure cost and complexity while preserving foundational deployment and operational learning objectives.

The architecture does not demonstrate independent host-level availability or disaster resilience.

### 6.2 Logical Environment Isolation

Staging and production operate within separate logical environments while sharing physical infrastructure.

This adaptation supports environment-specific configuration and deployment management.

It does not provide the security or availability boundaries associated with independently hosted environments.

### 6.3 Linux-Native Scheduling

systemd provides reconciliation scheduling without requiring a dedicated orchestration controller.

This adaptation remains appropriate provided scheduling, interruption recovery and concurrency behavior satisfy the established requirements.

### 6.4 Shared Observability

Shared observability infrastructure reduces resource consumption.

Environment-specific telemetry and restricted access must preserve meaningful operational separation.

Monitoring remains subject to shared host failure.

### 6.5 Native Logging

Docker-native structured logging and journald provide foundational diagnostic capabilities.

Centralized aggregation is deliberately deferred.

The resulting limitations in cross-component log correlation shall remain documented.

### 6.6 Local Database Backups

Local backups support controlled database recovery demonstrations.

They do not establish independent disaster recovery protection against complete host or storage-device loss.

This limitation must remain explicit in recovery claims.

## 7. Required Architectural Refinements

The review identified eight architectural refinements.

| ID | Refinement | Primary concern |
|---|---|---|
| AR-001 | Repository governance and release authorization | Unauthorized changes and excessive workflow privileges |
| AR-002 | Threat modeling and trusted execution boundaries | Untrusted deployment data and arbitrary execution |
| AR-003 | Reconciliation reliability | Concurrent execution, interruption and non-idempotent behavior |
| AR-004 | Deployment state and failure visibility | Hidden drift and uncontrolled retry behavior |
| AR-005 | Artifact trust verification | Valid but unauthorized or incorrectly sourced artifacts |
| AR-006 | Service reliability and recovery objectives | Unmeasurable reliability and recovery claims |
| AR-007 | Software delivery performance measurement | Insufficient evidence of delivery performance |
| AR-008 | Operational limitations and resource governance | Unsupported resilience claims and resource exhaustion |

These refinements have been accepted and shall be documented in Architectural Addendum 001.

They supplement the existing architectural decisions without requiring a fundamental architectural redesign.

## 8. Deliberately Deferred Capabilities

The review does not establish a requirement to introduce the following capabilities into Horizon 01:

| Capability | Deferral rationale |
|---|---|
| Kubernetes | Docker Compose satisfies foundational deployment requirements. |
| Cloud infrastructure | Local execution satisfies current operational demonstration requirements. |
| Dedicated GitOps controller | Ansible and systemd provide the proposed reconciliation foundation. |
| Dedicated secrets platform | Native secret management capabilities are the initial approach. |
| Centralized log aggregation | Native structured logging satisfies foundational diagnostic requirements. |
| Distributed tracing | Current application scope does not justify additional tracing infrastructure. |
| Service mesh | No established requirement justifies the additional complexity. |
| Multi-host high availability | Incompatible with current project constraints and foundational scope. |
| Advanced deployment strategies | Foundational deployment validation and rollback take priority. |

Deferred capabilities may be addressed in subsequent Horizon projects.

## 9. Compliance and Evidence Boundaries

The following distinctions shall govern public documentation and professional representations.

### 9.1 Architectural Alignment

Architectural alignment indicates that design intent is consistent with applicable engineering guidance.

### 9.2 Implementation Verification

Implementation verification establishes whether selected controls and operational behaviors function as required.

### 9.3 Formal Compliance

Formal compliance requires evaluation against the complete applicable requirements of a defined standard or certification framework.

Horizon 01 does not claim formal compliance, certification or independent assurance.

### 9.4 Public Engineering Claims

Public project documentation shall:

- Distinguish planned capabilities from verified capabilities.
- Identify applicable limitations.
- Support operational claims with evidence.
- Avoid unsupported maturity classifications.
- Avoid unsupported enterprise-scale reliability or security claims.

## 10. Review Outcome

**Outcome: Conditional acceptance.**

The proposed architecture is suitable for continued development as a foundational DevSecOps lifecycle demonstration.

The review does not identify a requirement for fundamental architectural redesign or additional technology platforms.

Continued progression requires:

1. Incorporation of the eight accepted architectural refinements.
2. Technology and resource feasibility verification.
3. Finalization of measurable acceptance criteria.
4. Implementation and verification of applicable controls.
5. Documentation of operational evidence and limitations.

Architectural acceptance does not constitute implementation acceptance.

## 11. Future Project Governance

Industry alignment review shall be a mandatory Stage 1 activity for subsequent Horizon engineering projects.

Each review shall:

- Identify relevant industry standards and engineering guidance.
- Evaluate proposed architectural decisions against applicable practices.
- Identify omissions and unnecessary complexity.
- Document deliberate architectural adaptations.
- Establish necessary refinements.
- Distinguish architectural intent from verified implementation.

Industry guidance shall inform independent engineering judgment rather than replace it.

Architectural deviations may be accepted when supported by documented technical reasoning and appropriate evaluation of consequences.

## 12. Reference Management

The references identified in this document provide the foundation for the architectural review.

Applicable versions, specific requirements and implementation guidance shall be confirmed when translating architectural intent into implementation acceptance criteria.

Changes to referenced guidance shall be evaluated where relevant to project implementation or subsequent maintenance.

---

**Guiding principles:** Small scope. Complete lifecycle. Public deliverable. Genuine understanding. Industry alignment.
