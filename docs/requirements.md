# Project Requirements

**Project:** Horizon 01 — DevSecOps Lifecycle\
**Date:** December 19, 2026\
**Status:** Accepted requirements; implementation verification pending

## 1. Purpose

Horizon 01 shall demonstrate the complete DevSecOps lifecycle through a functional, publicly demonstrable engineering project utilizing established industry technologies and practices.

The project shall emphasize automation, security, reliability, maintainability, operational accountability and continuous improvement while maintaining proportionate architectural complexity.

## 2. Project Objectives

The project shall:

- Demonstrate transferable professional engineering competencies.
- Utilize established industry technologies wherever practical.
- Integrate security and automation throughout the software delivery lifecycle.
- Produce measurable and reproducible engineering outcomes.
- Maintain comprehensive, version-controlled documentation.
- Support professional development and engineering employment objectives.

## 3. Functional Requirements

### 3.1 Application Management

| ID | Requirement |
|---|---|
| FR-001 | The project shall utilize an existing Go REST API as its application workload. |
| FR-002 | Application modifications shall be limited to requirements necessary for deployment, security, observability, reliability and operational demonstration. |
| FR-003 | Existing application functionality shall be preserved unless a documented requirement justifies modification. |
| FR-004 | Application source attribution and redistribution permissions shall be verified before incorporation into the public repository. |

### 3.2 Continuous Integration

| ID | Requirement |
|---|---|
| FR-005 | Application and infrastructure changes shall be maintained under version control. |
| FR-006 | Applicable source code changes shall trigger automated integration workflows. |
| FR-007 | Integration workflows shall perform applicable functional, security and configuration validation. |
| FR-008 | Failed mandatory validation shall prevent release authorization. |
| FR-009 | Build and validation outcomes shall be recorded and accessible for review. |

### 3.3 Artifact Management

| ID | Requirement |
|---|---|
| FR-010 | Application releases shall be packaged as container images. |
| FR-011 | Release artifacts shall be stored in an established container registry. |
| FR-012 | Release artifacts shall be identified by immutable digests. |
| FR-013 | The same validated application artifact shall be promoted between staging and production environments without rebuilding. |
| FR-014 | Environment-specific configuration shall remain independent of the application artifact. |
| FR-015 | Release artifacts shall include a Software Bill of Materials and verifiable build provenance. |
| FR-016 | Release artifacts shall be cryptographically signed and verified before deployment. |

### 3.4 Deployment Management

| ID | Requirement |
|---|---|
| FR-017 | The system shall maintain logically isolated staging and simulated production environments. |
| FR-018 | Validated releases shall be automatically authorized for staging deployment. |
| FR-019 | Production deployment shall require explicit authorization of a successfully validated staging release. |
| FR-020 | Git shall serve as the authoritative source of authorized deployment desired state. |
| FR-021 | Deployment automation shall retrieve authorized desired state and release artifacts through outbound connections. |
| FR-022 | Deployment automation shall periodically reconcile authorized desired state against actual environment state. |
| FR-023 | Authorized operators shall be able to manually invoke deployment automation. |
| FR-024 | Staging and production shall utilize the same deployment logic with environment-specific configuration. |
| FR-025 | Deployment automation shall validate required configuration and artifact trust information before modifying an environment. |
| FR-026 | Deployment success shall require successful post-deployment infrastructure, health and functional validation. |

### 3.5 Failure Detection and Recovery

| ID | Requirement |
|---|---|
| FR-027 | Failed post-deployment validation shall initiate automated application rollback when a known healthy release is available. |
| FR-028 | Rollback shall restore the last known healthy application release and compatible configuration. |
| FR-029 | Recovery operations shall include post-recovery validation. |
| FR-030 | A successful rollback shall not incorrectly classify the failed deployment as successful. |
| FR-031 | Failed rollback operations shall produce actionable diagnostic information and require corrective intervention. |
| FR-032 | Initial deployment failures without an available healthy release shall terminate safely. |
| FR-033 | Failed desired states shall be suppressed to prevent uncontrolled deployment retries. |
| FR-034 | Failed-state suppression shall not prevent continued observation, drift detection or alerting. |
| FR-035 | A failed desired state shall remain suppressed until superseded by a revised authorized desired state or explicitly authorized for retry. |
| FR-036 | Deployment automation shall distinguish authorized desired state, actual deployed state, last known healthy state and failed deployment state. |

### 3.6 Database Management

| ID | Requirement |
|---|---|
| FR-037 | Staging and production shall maintain independent database instances, credentials and persistent storage. |
| FR-038 | Database schema changes shall be version-controlled and managed through established migration tooling. |
| FR-039 | Automated releases shall require schema compatibility sufficient to support application rollback. |
| FR-040 | Database backups shall be generated automatically according to a documented schedule. |
| FR-041 | Backups shall be stored independently of active database volumes. |
| FR-042 | Database backup retention shall follow a documented policy. |
| FR-043 | Database restoration shall be independently authorized and shall not occur automatically during application rollback. |
| FR-044 | Backup integrity and restoration procedures shall be validated through actual recovery testing. |

### 3.7 Observability

| ID | Requirement |
|---|---|
| FR-045 | The system shall collect application and infrastructure metrics. |
| FR-046 | Application metrics shall include request volume, error rates and request latency. |
| FR-047 | Infrastructure metrics shall include container resource utilization and relevant resource saturation indicators. |
| FR-048 | Operational dashboards shall provide distinguishable staging and production telemetry. |
| FR-049 | The system shall detect and report service availability failures and significant application errors. |
| FR-050 | Deployment failures and unresolved reconciliation discrepancies shall generate actionable operational notifications. |
| FR-051 | Application logs shall use structured formatting. |
| FR-052 | Deployment automation and infrastructure diagnostics shall be retained and accessible for troubleshooting. |
| FR-053 | Observability infrastructure shall operate independently of individual application deployment lifecycles. |

### 3.8 Operational Maintenance

| ID | Requirement |
|---|---|
| FR-054 | The project shall demonstrate at least one dependency or container base-image maintenance cycle. |
| FR-055 | The project shall demonstrate at least one controlled operational incident and recovery exercise. |
| FR-056 | Operational procedures shall be documented through reproducible runbooks. |
| FR-057 | The project shall demonstrate at least one evidence-driven engineering improvement. |
| FR-058 | Performance testing shall establish baseline behavior and support comparative evaluation of improvements. |
| FR-059 | Operational and delivery measurements shall be recorded throughout implementation. |

## 4. Non-Functional Requirements

### 4.1 Security

| ID | Requirement |
|---|---|
| NFR-001 | Security controls shall be integrated throughout the software delivery lifecycle. |
| NFR-002 | Repository access and workflow permissions shall follow least-privilege principles. |
| NFR-003 | Authoritative repository branches shall be protected against unauthorized modifications. |
| NFR-004 | Build, artifact publishing and production deployment authorization permissions shall be separated where supported. |
| NFR-005 | Untrusted contributions shall not receive privileged credentials or local deployment execution access. |
| NFR-006 | Third-party GitHub Actions shall be pinned to immutable commit hashes. |
| NFR-007 | Secrets shall not be committed to version control, embedded in application artifacts or exposed through operational logs. |
| NFR-008 | Environment-specific credentials shall be managed independently. |
| NFR-009 | Application containers shall operate without root privileges unless a documented technical requirement justifies an exception. |
| NFR-010 | Network access and exposed service interfaces shall be restricted to operational requirements. |
| NFR-011 | Retrieved desired-state data shall be validated and shall not provide unrestricted arbitrary command execution. |
| NFR-012 | Executable deployment automation shall originate from explicitly trusted sources. |
| NFR-013 | Artifact verification shall establish the expected digest, authorized repository, trusted build identity and applicable provenance. |
| NFR-014 | Artifact verification failures shall prevent deployment without unnecessarily disrupting healthy services. |
| NFR-015 | Automated desired-state updates shall not recursively trigger unnecessary application builds. |
| NFR-016 | A documented threat model shall identify critical assets, trust boundaries, credible threats and corresponding controls. |
| NFR-017 | Known vulnerabilities shall be periodically reassessed and addressed according to the established security policy. |

### 4.2 Security Acceptance Policy

| Finding | Required disposition |
|---|---|
| Critical | Block release. |
| High | Block release unless explicitly accepted through documented risk assessment. |
| Medium | Report, assess and track remediation. |
| Low | Report and track as appropriate. |
| Detected secrets | Block release independently of vulnerability severity. |
| Artifact trust failure | Block deployment. |

Security exceptions shall include documented rationale, scope, mitigation and review conditions.

Automated security validation shall not be represented as proof that the system is free of vulnerabilities.

### 4.3 Reliability

| ID | Requirement |
|---|---|
| NFR-018 | Deployment automation shall be idempotent. |
| NFR-019 | Scheduled and manually initiated deployment operations shall respect shared concurrency controls. |
| NFR-020 | Deployment state and recovery records shall survive execution interruption. |
| NFR-021 | Interrupted operations shall evaluate actual environment state before resuming or recovering. |
| NFR-022 | Interrupted operations shall not incorrectly report successful completion. |
| NFR-023 | Repeated reconciliation of an already healthy and reconciled environment shall not cause unnecessary redeployment. |
| NFR-024 | Availability and latency Service Level Indicators shall be established. |
| NFR-025 | Measurable Service Level Objectives shall be established using baseline measurements and operational requirements. |
| NFR-026 | Recovery Point and Recovery Time Objectives shall be established and evaluated through recovery testing. |

### 4.4 Performance and Resource Efficiency

| ID | Requirement |
|---|---|
| NFR-027 | Infrastructure resource consumption shall remain proportionate to available host capacity. |
| NFR-028 | Resource budgets shall be established during feasibility verification. |
| NFR-029 | Metrics collection intervals, data retention and logging policies shall account for available resources. |
| NFR-030 | Performance testing shall use controlled workloads appropriate to the execution environment. |
| NFR-031 | Performance claims shall be supported by measured results and documented test conditions. |

### 4.5 Maintainability and Reproducibility

| ID | Requirement |
|---|---|
| NFR-032 | Application, infrastructure and automation configuration shall be version-controlled where appropriate. |
| NFR-033 | Non-secret configuration shall be traceable and recoverable through version control. |
| NFR-034 | Missing or invalid required configuration shall result in safe failure. |
| NFR-035 | Established tools and reusable automation shall be preferred over unnecessary custom implementations. |
| NFR-036 | Architectural decisions and deviations shall include documented rationale. |
| NFR-037 | Operational procedures shall be reproducible using documented prerequisites and instructions. |
| NFR-038 | Dependency and tooling versions shall be managed to support reproducible implementation and controlled maintenance. |
| NFR-039 | Additional technologies shall require a demonstrated unmet requirement. |

### 4.6 Environment Isolation

| ID | Requirement |
|---|---|
| NFR-040 | Staging and production application containers shall remain logically isolated. |
| NFR-041 | Staging and production shall utilize separate application networks, configuration, credentials and persistent application data. |
| NFR-042 | Shared infrastructure dependencies and failure domains shall be explicitly documented. |
| NFR-043 | Logical environment isolation shall not be represented as independent host-level security or availability isolation. |

## 5. Testing and Validation Requirements

| ID | Requirement |
|---|---|
| TVR-001 | Application unit and integration tests shall validate relevant application behavior. |
| TVR-002 | HTTP functional tests shall validate representative application interfaces. |
| TVR-003 | Infrastructure and automation configuration shall undergo automated validation. |
| TVR-004 | Mandatory security controls shall undergo positive and negative testing. |
| TVR-005 | Post-deployment smoke tests shall validate application functionality. |
| TVR-006 | Controlled deployment failures shall validate rollback and recovery behavior. |
| TVR-007 | Repeated execution, concurrent invocation and interrupted execution shall be tested. |
| TVR-008 | Unauthorized artifact and deployment authorization scenarios shall be tested. |
| TVR-009 | Database backup and restoration procedures shall be tested. |
| TVR-010 | Monitoring, alerting and diagnostic capabilities shall be validated through controlled operational scenarios. |
| TVR-011 | Performance testing shall support baseline measurement and evidence-driven improvement. |
| TVR-012 | Test results shall be traceable to applicable requirements and acceptance criteria. |

## 6. Engineering Measurement Requirements

| ID | Requirement |
|---|---|
| EMR-001 | Deployment frequency shall be recorded. |
| EMR-002 | Change lead time shall be recorded. |
| EMR-003 | Change failure rate shall be recorded. |
| EMR-004 | Failed deployment recovery time shall be recorded. |
| EMR-005 | Deployment rework rate shall be recorded. |
| EMR-006 | Measurement definitions, collection methods and observation periods shall be documented. |
| EMR-007 | Measurement limitations, including sample size and execution environment, shall be acknowledged. |
| EMR-008 | Measurements shall support engineering evaluation and continuous improvement rather than unsupported organizational performance classifications. |

## 7. Documentation Requirements

| ID | Requirement |
|---|---|
| DR-001 | Project documentation shall be maintained under version control. |
| DR-002 | Architectural decisions shall be recorded with rationale and consequences. |
| DR-003 | Architectural decisions shall undergo review against applicable industry standards and engineering practices. |
| DR-004 | Technology feasibility shall be verified and documented before implementation commitments are finalized. |
| DR-005 | Implementation acceptance criteria shall be measurable and traceable to project requirements. |
| DR-006 | Operational risks, limitations, mitigations and accepted deviations shall be documented. |
| DR-007 | Operational runbooks, incident reports, test results and engineering measurements shall be maintained as applicable. |
| DR-008 | Public project documentation shall distinguish planned capabilities from verified accomplishments. |
| DR-009 | Mandatory Git checkpoints shall preserve meaningful engineering milestones. |
| DR-010 | Project documentation shall avoid unnecessary duplication and remain proportionate to project scope. |

## 8. Project Constraints

The following constraints establish the acceptable operational boundaries of Project 01.

| Constraint | Description |
|---|---|
| Execution environment | Local Linux environment operating through WSL2. |
| Host availability | Single physical host without host-level high availability. |
| Environment isolation | Logical isolation using shared underlying host infrastructure. |
| Hardware capacity | Limited memory, processing and storage resources. |
| Observability | Shared monitoring infrastructure serving both environments. |
| Backup resilience | Local recovery capability without guaranteed protection against complete device loss. |
| Operational staffing | Individual operator with limited separation of duties. |
| Production environment | Simulated production without external customer commitments. |
| Financial resources | Preference for open-source and suitable free-tier technologies. |
| Project scope | Foundational lifecycle demonstration rather than enterprise-scale infrastructure. |

## 9. Out-of-Scope Capabilities

The following capabilities are deliberately deferred:

- Kubernetes orchestration.
- Cloud infrastructure provisioning.
- Dedicated GitOps controllers.
- Dedicated secrets management platforms.
- Centralized log aggregation.
- Distributed tracing.
- Multi-host high availability.
- Service mesh architecture.
- Blue-green and canary deployment strategies.
- Formal regulatory or security compliance certification.

Deferred capabilities may be considered in subsequent Horizon engineering projects.

## 10. Requirements Governance

Requirements shall be maintained in accordance with the approved architectural decisions and architectural addendums.

Changes shall require documented justification and evaluation of their impact on project scope, security, reliability, resource consumption and implementation effort.

Technology feasibility findings may necessitate controlled requirements or architectural adjustments.

Numeric performance targets, resource budgets, retention periods, execution intervals and recovery objectives shall be established through feasibility verification and baseline measurement rather than unsupported assumptions.

Project completion shall be determined by verified satisfaction of approved acceptance criteria.

---

**Guiding principles:** Small scope. Complete lifecycle. Public deliverable. Genuine understanding. Industry alignment.
