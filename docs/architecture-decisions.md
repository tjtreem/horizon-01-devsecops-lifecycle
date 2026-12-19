# Architectural Decision Records

**Project:** Horizon 01 — DevSecOps Lifecycle\
**Date:** December 19, 2026\
**Status:** Accepted — subject to feasibility verification

## 1. Purpose

This document records the architectural decisions governing Horizon 01.

Each Architectural Decision Record (ADR) captures the context, decision, rationale and consequences associated with a significant architectural choice.

Accepted decisions shall remain authoritative unless superseded through a documented architectural revision.

## 2. Decision Register

| ID | Decision | Status |
|---|---|---|
| ADR-001 | Existing application workload | Accepted |
| ADR-002 | Dedicated public repository | Accepted |
| ADR-003 | Local execution environment | Accepted |
| ADR-004 | Environment-specific delivery strategy | Accepted |
| ADR-005 | Immutable artifact promotion | Accepted |
| ADR-006 | Automated application rollback | Accepted |
| ADR-007 | Logical environment isolation | Accepted |
| ADR-008 | Foundational observability | Accepted |
| ADR-009 | Integrated security and acceptance policy | Accepted |
| ADR-010 | Externalized configuration and secrets | Accepted |
| ADR-011 | Operational maintenance and continuous improvement | Accepted |
| ADR-012 | Comprehensive lifecycle validation | Accepted |
| ADR-013 | Docker and Docker Compose | Accepted |
| ADR-014 | GitHub Actions | Accepted |
| ADR-015 | Docker Hub | Accepted |
| ADR-016 | Pull-based deployment execution | Accepted |
| ADR-017 | Git-authoritative desired state | Accepted |
| ADR-018 | Failed desired-state suppression | Accepted |
| ADR-019 | Ansible deployment automation | Accepted |
| ADR-020 | systemd reconciliation scheduling | Accepted |
| ADR-021 | Shared observability infrastructure | Accepted |
| ADR-022 | Native structured logging | Accepted |
| ADR-023 | Security validation toolchain | Accepted |
| ADR-024 | Software supply chain security | Accepted |
| ADR-025 | PostgreSQL lifecycle management | Accepted |
| ADR-026 | Testing and verification toolchain | Accepted |
| ADR-027 | Single-repository organization | Accepted |
| ADR-028 | Architectural proportionality and scope control | Accepted |

## ADR-001 — Existing Application Workload

**Status:** Accepted

### Context

The primary objective is to demonstrate DevSecOps engineering competencies rather than develop another application from the ground up.

An existing Go REST API provides a functional application workload suitable for demonstrating software delivery and operational practices.

### Decision

Reuse the existing Go REST API as the application workload.

Limit application modifications to requirements necessary for deployment, security, observability, reliability and operational validation.

### Rationale

Reusing an existing application reduces development overhead and concentrates engineering effort on the intended lifecycle objectives.

### Consequences

- Existing application functionality and dependencies must be understood.
- Application source attribution and redistribution permissions must be verified.
- Operational modifications must have documented justification.
- Existing application limitations may influence implementation.

## ADR-002 — Dedicated Public Repository

**Status:** Accepted

### Context

The project must provide publicly accessible evidence of engineering competencies without unnecessarily modifying the original application repository.

### Decision

Establish a dedicated public GitHub repository for Horizon 01.

Preserve the original application repository independently.

### Rationale

A dedicated repository provides clear project ownership, architectural history, documentation and implementation evidence.

### Consequences

- Application source incorporation requires licensing and attribution verification.
- Public repository content must not contain sensitive information.
- Repository protections and workflow permissions must be configured appropriately.
- Project history shall remain independently traceable.

## ADR-003 — Local Execution Environment

**Status:** Accepted

### Context

The project must demonstrate operational deployment without introducing unnecessary hosting expenses or cloud infrastructure complexity.

### Decision

Deploy application and supporting infrastructure within the existing local execution environment.

A publicly accessible live application is not required.

### Rationale

Local deployment satisfies the foundational lifecycle objectives while controlling cost and infrastructure complexity.

### Consequences

- Deployment availability depends on the local host.
- Hardware limitations must be evaluated.
- External availability and enterprise-scale resilience are not demonstrated.
- Operational evidence must be published through documentation, test results and other appropriate artifacts.

## ADR-004 — Environment-Specific Delivery Strategy

**Status:** Accepted

### Context

The project must demonstrate automated software delivery while preserving deliberate control over production release authorization.

### Decision

Implement continuous deployment to staging and continuous delivery to simulated production.

Staging releases shall be automatically authorized following successful prerequisite validation.

Production releases shall require explicit human authorization before automated deployment.

### Rationale

This demonstrates both automated deployment and controlled release governance without requiring manual execution of deployment procedures.

### Consequences

- Staging validation must precede production promotion.
- Production authorization must be traceable.
- Deployment automation must support both environments.
- Production authorization must not bypass mandatory validation.

## ADR-005 — Immutable Artifact Promotion

**Status:** Accepted

### Context

Rebuilding application artifacts separately for each environment introduces opportunities for inconsistency and undermines release validation.

### Decision

Adopt a build-once, promote-many strategy.

Identify application artifacts by immutable container image digests and maintain environment-specific configuration independently.

Where practical, retain the application workload for subsequent Horizon projects.

### Rationale

Immutable artifact promotion improves reproducibility, traceability and confidence that production receives the artifact validated in staging.

### Consequences

- Deployment configuration must reference immutable digests.
- Runtime configuration must remain external to application artifacts.
- Artifact identity must be verified before deployment.
- Environment-specific builds are not permitted for the same promoted release.

## ADR-006 — Automated Application Rollback

**Status:** Accepted

### Context

A deployment may pass pre-release validation but fail after entering its operational environment.

### Decision

Automatically attempt restoration of the last known healthy application release following failed post-deployment validation.

Validate both deployment and recovery outcomes using infrastructure, application health and representative functional checks.

### Rationale

Automated rollback reduces recovery time and demonstrates reliable failure handling.

### Consequences

- Last known healthy release information must be maintained.
- Recovery success must be independently verified.
- A failed release remains recorded as failed even when rollback succeeds.
- Diagnostic evidence must be preserved.
- Failed rollback requires appropriate operator intervention.
- Initial deployment failure must terminate safely when no healthy release exists.
- Database schema compatibility must support application rollback.
- Zero-downtime recovery is not guaranteed.

## ADR-007 — Logical Environment Isolation

**Status:** Accepted

### Context

The project requires distinct staging and production environments but operates on a single physical host.

### Decision

Establish logical environment isolation through separate application containers, networks, configuration, credentials, database instances and persistent storage.

### Rationale

Logical isolation demonstrates environment management and reduces unintended cross-environment interference without requiring additional physical infrastructure.

### Consequences

- Environment-specific configuration and data must remain independent.
- Shared host infrastructure introduces common failure domains.
- Logical isolation does not constitute independent host-level security isolation.
- Concurrent resource consumption must be evaluated.

## ADR-008 — Foundational Observability

**Status:** Accepted

### Context

Operational reliability requires visibility into application behavior, infrastructure utilization and service failures.

### Decision

Implement foundational observability consisting of:

- Request volume, error rates and request latency.
- Container CPU and memory utilization.
- Structured application logging.
- Operational dashboards.
- Basic availability and application error alerting.

Defer distributed tracing.

### Rationale

These capabilities provide meaningful operational visibility while maintaining proportionate complexity.

### Consequences

- Application instrumentation may be required.
- Telemetry must distinguish staging and production.
- Alert thresholds must be established using operational evidence.
- Metrics and logging retention must account for host resources.

## ADR-009 — Integrated Security and Acceptance Policy

**Status:** Accepted

### Context

Security must be incorporated throughout the lifecycle rather than treated as a separate final validation activity.

### Decision

Adopt standards-informed security practices and mandatory automated security validation.

Establish the following security acceptance policy:

| Finding | Disposition |
|---|---|
| Critical vulnerability | Block release |
| High vulnerability | Block unless explicitly accepted through documented risk assessment |
| Medium vulnerability | Report, assess and track |
| Low vulnerability | Report and track as appropriate |
| Detected secret | Block release independently of vulnerability severity |
| Artifact trust failure | Block deployment |

Incorporate applicable least-privilege, non-root execution, network restriction and periodic vulnerability reassessment practices.

### Rationale

Integrated security reduces preventable risks and provides demonstrable security governance.

### Consequences

- Security validation must participate in release eligibility.
- Exceptions require documented justification and review conditions.
- Security findings must remain traceable.
- Industry guidance informs implementation without establishing formal compliance.
- Automated validation does not guarantee vulnerability-free operation.

## ADR-010 — Externalized Configuration and Secrets

**Status:** Accepted

### Context

Embedding configuration or credentials within application artifacts undermines portability, security and reproducibility.

### Decision

Maintain environment-specific configuration independently of application artifacts.

Version-control non-secret configuration and manage credentials using appropriate native platform capabilities.

Defer dedicated secrets management platforms.

### Rationale

Externalized configuration supports immutable artifact promotion while reducing credential exposure.

### Consequences

- Configuration revisions must be traceable and recoverable.
- Staging and production credentials must remain independent.
- Secrets must not appear in repository content, artifacts or logs.
- Missing or invalid configuration must result in safe failure.
- Local secret management mechanisms require feasibility verification.

## ADR-011 — Operational Maintenance and Continuous Improvement

**Status:** Accepted

### Context

A complete lifecycle demonstration must extend beyond successful initial deployment.

### Decision

Demonstrate operational maintenance, incident response, database recovery and evidence-driven improvement.

The minimum demonstration shall include:

- One dependency or container base-image maintenance cycle.
- One controlled operational incident and recovery exercise.
- One evidence-driven engineering improvement.
- Documented operational runbooks.
- Verified database backup and restoration.

### Rationale

Operational activities demonstrate engineering competencies beyond application delivery and establish a foundation for continuous improvement.

### Consequences

- Operational activities must produce verifiable evidence.
- Baseline measurements must support improvement claims.
- Deployment and recovery measurements must be recorded.
- Documentation alone does not satisfy operational demonstration requirements.

## ADR-012 — Comprehensive Lifecycle Validation

**Status:** Accepted

### Context

Successful execution of a nominal deployment does not establish reliability, security or recoverability.

### Decision

Implement proportionate lifecycle validation covering application behavior, infrastructure, security, deployment, recovery and observability.

Critical controls shall undergo both positive and negative testing.

### Rationale

Meaningful acceptance scenarios establish confidence that the system behaves correctly under expected and adverse conditions.

### Consequences

- Requirements must be traceable to acceptance criteria.
- Controlled failure scenarios must be reproducible.
- Security controls must demonstrate rejection of unauthorized or invalid conditions.
- Testing scope must remain proportionate to project objectives.

## ADR-013 — Docker and Docker Compose

**Status:** Accepted

### Context

The project requires reproducible application packaging and management of multiple local infrastructure components.

### Decision

Use Docker for containerization and Docker Compose for declarative infrastructure configuration.

Defer Kubernetes orchestration.

### Rationale

Docker and Docker Compose satisfy the current deployment and environment management requirements with lower operational complexity.

### Consequences

- Container images and Compose configuration must be validated.
- Environment isolation must be implemented through appropriate Compose project and network configuration.
- Shared Docker infrastructure remains a common failure domain.
- Kubernetes-specific competencies will be addressed in subsequent projects.

## ADR-014 — GitHub Actions

**Status:** Accepted

### Context

The project requires established continuous integration and release automation capabilities.

A persistent self-hosted runner with access to local Docker infrastructure would introduce unnecessary security exposure for a public repository.

### Decision

Use GitHub Actions with GitHub-hosted runners for application build, testing, security validation and artifact publishing.

Defer Jenkins and persistent self-hosted runner infrastructure.

### Rationale

GitHub Actions integrates directly with the repository and reduces local infrastructure requirements while demonstrating widely applicable CI/CD practices.

### Consequences

- Workflow permissions and credentials must be restricted.
- Third-party actions must be pinned to immutable commit hashes.
- Hosted runner capabilities and applicable usage limits require verification.
- Local deployment must operate independently of direct workflow execution access.

## ADR-015 — Docker Hub

**Status:** Accepted

### Context

The project requires an established registry for distributing immutable application container artifacts.

### Decision

Use Docker Hub as the application artifact registry.

Deployment shall reference immutable image digests rather than mutable tags.

### Rationale

Docker Hub provides established container distribution capabilities and aligns with the selected containerization technology.

### Consequences

- Registry access and publishing credentials must be controlled.
- Artifact retention and applicable free-tier limitations require verification.
- Signature, SBOM and provenance compatibility must be evaluated.
- Registry availability is an external dependency.

## ADR-016 — Pull-Based Deployment Execution

**Status:** Accepted

### Context

Direct execution access from public repository workflows to the local deployment environment would introduce unnecessary security and networking complexity.

### Decision

Use pull-based local deployment execution.

The local environment shall initiate outbound connections to retrieve authorized desired state and application artifacts.

### Rationale

Pull-based execution reduces inbound exposure and separates cloud-hosted integration workflows from privileged local deployment operations.

### Consequences

- A local reconciliation mechanism is required.
- Deployment timing depends on reconciliation scheduling and host availability.
- Public repository workflows shall not receive arbitrary local execution access.
- Retrieved deployment data must be validated.

## ADR-017 — Git-Authoritative Desired State

**Status:** Accepted

### Context

Artifact availability alone does not establish whether an artifact is authorized for deployment.

### Decision

Use Git as the authoritative source of authorized deployment desired state.

Staging authorization shall occur automatically following successful release validation.

Production authorization shall require explicit approval.

Desired state shall identify the authorized artifact digest and applicable configuration revision.

### Rationale

Git-authoritative desired state establishes traceable deployment intent and supports declarative reconciliation.

### Consequences

- Artifact publishing and deployment authorization remain distinct operations.
- Desired and actual deployment states must be independently observable.
- Authoritative repository changes require appropriate protection.
- The implementation is GitOps-inspired and shall not claim full GitOps alignment until applicable principles are demonstrated.

## ADR-018 — Failed Desired-State Suppression

**Status:** Accepted

### Context

Following successful rollback, the authorized desired state may still reference the failed release.

Unrestricted reconciliation could repeatedly deploy the same failed release and destabilize the environment.

### Decision

Record and suppress failed artifact and configuration combinations.

Continue observing actual state and reporting unresolved desired-state discrepancies.

Resume deployment only when revised desired state is authorized or an explicit authorized retry occurs.

### Rationale

Failed-state suppression prevents uncontrolled retry cycles while preserving the integrity and visibility of authoritative deployment intent.

### Consequences

- Desired, actual, last known healthy and failed states must remain distinguishable.
- Failed-state records must persist across executions.
- Successful rollback does not eliminate desired-state drift.
- Reconciliation must continue observing suppressed environments.
- Deployment automation must not automatically rewrite Git desired state to conceal failure.

## ADR-019 — Ansible Deployment Automation

**Status:** Accepted

### Context

The project requires established automation for local deployment, configuration management, validation and recovery.

### Decision

Use Ansible as the local deployment and operational automation executor.

Prefer established Ansible modules over unnecessary custom scripts or command execution.

### Rationale

Ansible provides widely applicable automation capabilities and supports reproducible, declarative and idempotent operational procedures.

### Consequences

- Ansible dependencies and required collections must be managed.
- Automation must undergo syntax and quality validation.
- Idempotence must be explicitly verified.
- Executable automation must remain within the trusted execution boundary.
- Custom logic may be introduced only where established modules do not adequately satisfy requirements.

## ADR-020 — systemd Reconciliation Scheduling

**Status:** Accepted

### Context

Pull-based deployment requires a reliable mechanism for periodically initiating reconciliation.

### Decision

Use systemd services and timers to initiate scheduled reconciliation and applicable operational maintenance.

Support authorized manual invocation using the same execution and concurrency controls.

### Rationale

systemd provides established Linux-native scheduling, service management and diagnostic capabilities without requiring a dedicated orchestration platform.

### Consequences

- systemd behavior within WSL2 requires feasibility verification.
- Scheduled and manual operations must respect concurrency controls.
- Execution outcomes shall be accessible through journald and persistent records.
- Reconciliation availability depends on the local execution environment.
- Execution intervals must account for operational requirements and resource limitations.

## ADR-021 — Shared Observability Infrastructure

**Status:** Accepted

### Context

Independent observability stacks for each environment would increase resource consumption without materially advancing foundational project objectives.

### Decision

Implement shared observability infrastructure using:

- Prometheus.
- Grafana.
- Alertmanager.
- cAdvisor.

Operate observability infrastructure independently of individual application deployment lifecycles.

### Rationale

A shared stack provides meaningful monitoring, visualization and alerting while conserving local resources.

### Consequences

- Environment-specific telemetry must remain distinguishable.
- Access to operational interfaces must be restricted.
- Resource consumption and retention must be evaluated.
- Monitoring infrastructure shares the underlying host failure domain.
- Application deployments must not unnecessarily restart observability infrastructure.

## ADR-022 — Native Structured Logging

**Status:** Accepted

### Context

Centralized log aggregation would introduce additional infrastructure and resource consumption.

Foundational operational diagnostics can be achieved using established native logging capabilities.

### Decision

Use structured application logs captured through Docker-native logging mechanisms.

Use journald for deployment automation and applicable system diagnostics.

Defer centralized logging platforms, including Loki and Grafana Alloy.

### Rationale

Native logging satisfies foundational troubleshooting and operational evidence requirements without introducing unnecessary infrastructure.

### Consequences

- Application logs must use consistent structured formatting.
- Logging must avoid credential and sensitive information exposure.
- Log retention must account for storage limitations.
- Cross-environment log investigation may require separate retrieval operations.
- Centralized logging competencies may be addressed in subsequent projects.

## ADR-023 — Security Validation Toolchain

**Status:** Accepted

### Context

The project requires complementary security validation capabilities covering source code, dependencies, secrets and container artifacts.

### Decision

Adopt the following proposed security toolchain:

| Technology | Responsibility |
|---|---|
| SonarQube Cloud | Code quality and applicable static security analysis |
| CodeQL | Static application security analysis |
| GitHub security capabilities | Repository security and applicable secret detection |
| Gitleaks | Mandatory secret detection fallback where native capabilities are insufficient |
| Dependabot | Dependency vulnerability notification and update assistance |
| Govulncheck | Go-specific vulnerability assessment |
| Trivy | Container vulnerability assessment and SBOM generation |

### Rationale

Established security tools provide complementary validation coverage and demonstrate transferable DevSecOps competencies.

### Consequences

- Tool availability, integration compatibility and free-tier capabilities require verification.
- Mandatory release gates must implement the approved security acceptance policy.
- Overlapping tool capabilities must be evaluated to avoid unnecessary duplication.
- Dependabot notifications alone do not constitute a mandatory release gate.
- Additional security tools require demonstrated justification.

## ADR-024 — Software Supply Chain Security

**Status:** Accepted

### Context

Container artifact identity alone does not establish trustworthy origin, build provenance or authorization.

### Decision

Implement foundational software supply chain security using:

- Trivy-generated Software Bills of Materials.
- GitHub Artifact Attestations for build provenance.
- Sigstore Cosign for artifact signing and verification.
- Immutable third-party GitHub Action references.
- Least-privilege workflow permissions.
- Pre-deployment artifact verification through local automation.

### Rationale

These controls strengthen artifact integrity, provenance and deployment trust while demonstrating established supply chain security practices.

### Consequences

- Artifact verification must establish expected digest and trusted build identity.
- Unsigned, modified or unauthorized artifacts must be rejected.
- Signature and attestation compatibility require feasibility verification.
- Verification failures must not unnecessarily disrupt healthy deployments.
- Implementation shall be evaluated against applicable SLSA guidance without unsupported compliance claims.

## ADR-025 — PostgreSQL Lifecycle Management

**Status:** Accepted

### Context

The application depends on persistent relational data.

Application deployment and rollback must account for database state and schema compatibility.

### Decision

Use independent PostgreSQL instances and persistent volumes for staging and production.

Use Goose for database schema migration management, subject to application compatibility verification.

Use PostgreSQL-native pg_dump and pg_restore utilities for database backup and recovery, supported by Ansible and systemd automation.

### Rationale

Established database tooling supports reproducible schema management and recoverability without introducing unnecessary custom database infrastructure.

### Consequences

- Database credentials and storage must remain environment-specific.
- Schema changes must support application rollback compatibility.
- Database restoration must be independently authorized.
- Application rollback shall not automatically restore database backups.
- Backups must reside outside active database volumes.
- Actual restoration testing is mandatory.
- Backup retention, recovery objectives and storage requirements require verification.
- Local backups do not guarantee protection against complete device loss.

## ADR-026 — Testing and Verification Toolchain

**Status:** Accepted

### Context

Different lifecycle components require complementary validation mechanisms.

### Decision

Use established testing and verification tools appropriate to each validation domain.

| Domain | Technology or Mechanism |
|---|---|
| Application testing | Go testing framework |
| HTTP testing | Go net/http and httptest |
| Deployment functional validation | Ansible uri |
| Automation validation | Ansible Lint |
| Infrastructure validation | Docker Compose configuration validation |
| Performance testing | Grafana k6 |
| Security validation | Approved security toolchain |
| Recovery validation | Controlled failure and restoration scenarios |

Execute performance testing on demand rather than operating unnecessary persistent testing infrastructure.

### Rationale

These mechanisms provide meaningful validation coverage while remaining proportionate to project scope and available resources.

### Consequences

- Tests must remain traceable to applicable acceptance criteria.
- Critical controls require positive and negative validation.
- Performance testing must use documented and controlled workloads.
- Recovery and observability capabilities must be demonstrated through actual operational scenarios.

## ADR-027 — Single-Repository Organization

**Status:** Accepted

### Context

Separating application, infrastructure and deployment configuration into multiple repositories would introduce additional coordination and governance overhead.

### Decision

Maintain a single public repository with logically separated responsibilities.

The conceptual organization shall include:

- Application source and build configuration.
- GitHub Actions workflows.
- Declarative deployment configuration.
- Ansible automation.
- Observability configuration.
- systemd service and timer definitions.
- System-level tests.
- Engineering documentation.

### Rationale

A single repository simplifies project navigation, version history, documentation and lifecycle coordination.

### Consequences

- Directory responsibilities must remain clear.
- Workflow triggers must distinguish application changes from desired-state and documentation changes.
- Automated desired-state updates must not recursively initiate unnecessary release workflows.
- Trusted executable automation and retrieved desired-state data must remain logically separated.
- Repository organization may be refined without introducing unnecessary complexity.

## ADR-028 — Architectural Proportionality and Scope Control

**Status:** Accepted

### Context

The project is intended to demonstrate foundational DevSecOps competencies efficiently.

Uncontrolled architectural expansion would increase implementation time, resource consumption and maintenance requirements while undermining the immediate professional development objectives.

### Decision

Freeze the accepted architectural scope subject to feasibility verification and necessary controlled revisions.

Introduce additional technologies only when an existing architectural component cannot adequately satisfy an established requirement.

Defer optional enhancements to subsequent Horizon projects.

### Rationale

Architectural proportionality preserves focus on meaningful engineering outcomes, project completion and demonstrable professional competencies.

### Consequences

- New technology proposals require documented justification.
- Optional capabilities shall not become implicit implementation requirements.
- Feasibility findings may necessitate controlled architectural revisions.
- Implementation shall prioritize functional completion, verification and operational evidence.
- Architectural complexity shall not be treated as an independent measure of engineering quality.

## 3. Decision Governance

Accepted architectural decisions shall remain authoritative throughout implementation unless formally revised.

Architectural revisions shall document:

- The affected decision.
- The reason for revision.
- Supporting technical evidence.
- Alternatives where applicable.
- Impact on requirements, security, reliability and project scope.
- The resulting decision and its consequences.

Superseded decisions shall remain accessible to preserve architectural history.

The industry alignment review and Architectural Addendum 001 supplement these decisions with additional governance, security, reliability and measurement requirements.

Technology feasibility verification shall determine whether implementation can proceed within the approved architecture or requires controlled revision.

---

**Guiding principles:** Small scope. Complete lifecycle. Public deliverable. Genuine understanding. Industry alignment.
