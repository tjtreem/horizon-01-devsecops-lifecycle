# System Architecture

**Project:** Horizon 01 — DevSecOps Lifecycle\
**Date:** December 19, 2026\
**Status:** Proposed architecture — feasibility verification pending

## 1. Architectural Purpose

Horizon 01 implements a complete DevSecOps lifecycle using an existing Go REST API, established industry technologies and a resource-conscious local execution environment.

The architecture prioritizes:

- Security throughout the software delivery lifecycle.
- Immutable artifact creation and promotion.
- Declarative deployment management.
- Automated validation and failure recovery.
- Operational visibility and accountability.
- Maintainability and reproducibility.
- Proportionate architectural complexity.

## 2. Architectural Principles

1. Build once, promote many.
2. Git is the authoritative source of authorized deployment desired state.
3. Deployment automation operates through outbound, pull-based reconciliation.
4. Security validation is an integral part of software delivery.
5. Deployment success requires verified operational health.
6. Failed deployments must not be concealed by successful recovery.
7. Operational decisions shall be supported by measurable evidence.
8. Established technologies shall be preferred over unnecessary custom implementations.
9. Architectural complexity shall remain proportionate to project requirements.

## 3. System Context

The system consists of three primary execution domains:

### 3.1 Source Control and Continuous Integration

GitHub provides source control, architectural documentation, deployment authorization and continuous integration capabilities.

GitHub-hosted runners execute application builds, automated tests, security validation and artifact publishing workflows.

### 3.2 Artifact Distribution

Docker Hub provides container artifact storage and distribution.

Application artifacts are identified by immutable digests and accompanied by applicable signatures, software bills of materials and build provenance.

Artifact availability does not independently constitute deployment authorization.

### 3.3 Local Execution Environment

A local WSL2 Linux environment provides the deployment execution boundary.

The environment hosts:

- Deployment reconciliation automation.
- Staging application infrastructure.
- Simulated production application infrastructure.
- Shared observability infrastructure.
- Operational records and database backups.

The local environment initiates outbound connections to external services. Public GitHub workflows do not receive direct execution access to the local deployment host.

## 4. Logical Architecture

The following diagram represents logical component relationships rather than finalized network topology.

```text
                  Developer / Operator
                          |
                          v
                  GitHub Repository
                          |
                          v
                GitHub Actions CI/CD
                          |
             Build / Test / Security
                          |
                          v
                  Artifact Publishing
                          |
                          v
                     Docker Hub
                          ^
                          |
                  Outbound artifact pull
                          |
+------------------------------------------------+
|             Local Execution Environment        |
|                                                |
|  systemd Timer / Authorized Manual Invocation  |
|                       |                        |
|                       v                        |
|             Ansible Reconciliation             |
|                       |                        |
|            Desired State / Verification        |
|                       |                        |
|             +---------+---------+              |
|             |                   |              |
|             v                   v              |
|       Staging Environment  Production Env.    |
|       +----------------+   +----------------+  |
|       | Go Application |   | Go Application |  |
|       | PostgreSQL     |   | PostgreSQL     |  |
|       | Network        |   | Network        |  |
|       | Storage        |   | Storage        |  |
|       +----------------+   +----------------+  |
|             |                   |              |
|             +---------+---------+              |
|                       |                        |
|                       v                        |
|            Shared Observability                |
|     Prometheus / Grafana / Alertmanager        |
|                    cAdvisor                    |
|                                                |
|       Operational Records / Database Backups   |
+------------------------------------------------+
```

Deployment reconciliation also retrieves authorized desired state from GitHub through outbound connections.

## 5. Component Responsibilities

| Component | Responsibility |
|---|---|
| Git | Version control and change history |
| GitHub | Repository hosting, collaboration and deployment authorization |
| GitHub Actions | Automated integration, validation, build and publishing workflows |
| Go REST API | Application workload |
| Docker | Container image creation and execution |
| Docker Compose | Declarative application and observability infrastructure |
| Docker Hub | Container artifact distribution |
| Ansible | Deployment reconciliation, validation, recovery and operational automation |
| systemd | Scheduled automation execution and service lifecycle management |
| PostgreSQL | Persistent application data |
| Goose | Database schema migration management, subject to compatibility verification |
| Prometheus | Metrics collection and alert rule evaluation |
| Grafana | Operational visualization and dashboards |
| Alertmanager | Alert routing and notification management |
| cAdvisor | Container resource metrics |
| Docker logging | Application log capture and retention |
| journald | Deployment automation and system diagnostic logging |
| Grafana k6 | Controlled application performance testing |

## 6. Repository Architecture

The project shall use a single public repository with logically separated application, infrastructure, automation and documentation responsibilities.

The proposed repository structure is:

```text
horizon-01-devsecops-lifecycle/
├── .github/
│   └── workflows/
├── app/
├── deploy/
├── ansible/
├── observability/
├── systemd/
├── tests/
├── docs/
└── README.md
```

### Directory Responsibilities

| Directory | Responsibility |
|---|---|
| .github/workflows/ | Continuous integration and release workflows |
| app/ | Application source code and application build configuration |
| deploy/ | Declarative deployment definitions and non-secret environment configuration |
| ansible/ | Trusted deployment and operational automation |
| observability/ | Metrics, dashboards and alerting configuration |
| systemd/ | Automation service and timer definitions |
| tests/ | System-level validation and operational test scenarios |
| docs/ | Architectural, operational and engineering documentation |

The final directory structure shall be refined during implementation where necessary without introducing unnecessary organizational complexity.

## 7. Software Delivery Architecture

### 7.1 Continuous Integration

Applicable application changes initiate automated integration workflows.

Integration workflows perform:

- Source code validation.
- Application unit and integration testing.
- Static application security analysis.
- Dependency vulnerability assessment.
- Secret detection.
- Applicable infrastructure and automation validation.

Mandatory validation failures prevent release authorization.

Workflow permissions shall be restricted to the minimum required capabilities.

Untrusted contributions shall not receive privileged credentials.

### 7.2 Artifact Creation

Following successful prerequisite validation, the application is packaged as a container image.

The release process shall:

1. Build the application container image.
2. Perform applicable container security validation.
3. Generate a Software Bill of Materials.
4. Publish the validated artifact.
5. Establish its immutable digest.
6. Generate applicable build provenance and cryptographic signatures.
7. Record release metadata required for deployment verification.

The exact sequencing of registry publication, signing and attestation shall be established during feasibility verification.

An artifact shall not become eligible for deployment until all mandatory release requirements are satisfied.

### 7.3 Artifact Promotion

Application artifacts shall be built once and promoted between environments without rebuilding.

Staging and production deployments shall reference the same immutable artifact digest for a given promoted release.

Environment-specific configuration shall remain external to the artifact.

### 7.4 Staging Authorization

Successful release validation automatically authorizes the applicable artifact for staging deployment through a controlled desired-state update.

The local deployment executor retrieves the authorized staging desired state during reconciliation.

Staging deployment success requires successful post-deployment validation.

### 7.5 Production Authorization

Production deployment requires explicit authorization of an artifact successfully validated in staging.

Authorization updates the production desired state through a controlled repository change.

The local deployment executor performs the authorized deployment automatically.

Production authorization shall not bypass artifact verification, configuration validation or post-deployment validation.

## 8. Deployment Architecture

### 8.1 Pull-Based Reconciliation

Deployment automation operates locally using Ansible.

A systemd timer periodically initiates reconciliation. Authorized manual invocation shall use the same execution and concurrency controls.

The reconciliation process shall:

1. Acquire the applicable execution lock.
2. Retrieve authorized desired state.
3. Validate desired-state data.
4. Inspect actual environment state.
5. Evaluate deployment eligibility.
6. Verify artifact identity and trust.
7. Validate environment configuration.
8. Perform necessary deployment operations.
9. Execute post-deployment validation.
10. Record the operational outcome.
11. Release the execution lock.

Already healthy and reconciled environments shall not undergo unnecessary redeployment.

### 8.2 Trusted Execution Boundary

Deployment automation shall distinguish executable operational logic from retrieved desired-state data.

Ansible playbooks, deployment templates and other executable automation shall originate from explicitly trusted sources.

Retrieved desired-state data shall be constrained to validated deployment parameters.

Desired-state data shall not provide unrestricted command execution or implicitly authorize modifications to trusted automation.

Updates to trusted executable automation shall follow a separately controlled and documented process.

### 8.3 Deployment State Model

The deployment executor shall maintain distinct representations of:

| State | Description |
|---|---|
| Desired state | Authorized artifact and configuration revision recorded in Git |
| Actual state | Artifact and configuration currently operating in the environment |
| Last known healthy state | Most recent release and configuration successfully validated |
| Failed state | Artifact and configuration combination associated with a failed deployment |

Deployment records shall persist independently of individual reconciliation executions.

State records shall support interruption recovery, failure suppression and operational investigation.

### 8.4 Operational Status Model

| Status | Meaning |
|---|---|
| Reconciled | Actual state matches authorized desired state and required validation succeeds |
| Pending | An authorized change awaits execution |
| Deploying | Deployment or associated validation is in progress |
| Degraded | Service operation or reconciliation is impaired, including unresolved desired-state discrepancies |
| Failed | A deployment or recovery operation has failed and requires appropriate intervention |

Operational status and historical deployment outcomes shall be recorded distinctly where necessary.

A failed release followed by successful rollback may restore service health while leaving the environment operationally degraded due to unresolved desired-state drift.

### 8.5 Concurrency and Interruption Recovery

Scheduled and manually initiated operations shall respect shared concurrency controls.

Deployment automation shall persist sufficient operational state to identify incomplete operations.

Following an interruption, reconciliation shall inspect actual environment state before determining whether to resume, recover or terminate an operation.

Incomplete operations shall not be reported as successful.

## 9. Failure Recovery Architecture

### 9.1 Post-Deployment Validation

A deployment shall not be considered successful until applicable validation confirms:

- Required infrastructure is operational.
- Application health checks succeed.
- Representative application interfaces function correctly.
- Required dependencies are accessible.
- Applicable configuration is valid.

### 9.2 Automated Application Rollback

If post-deployment validation fails, the deployment executor shall attempt to restore the last known healthy application artifact and compatible configuration.

Recovery shall include independent post-rollback validation.

The original deployment shall remain recorded as failed regardless of successful recovery.

### 9.3 Failed-State Suppression

A failed artifact and configuration combination shall be recorded and suppressed following deployment failure.

Subsequent reconciliation shall continue inspecting actual state and reporting unresolved discrepancies without repeatedly deploying the suppressed combination.

Suppression shall remain effective until:

- A revised desired state is authorized; or
- An explicit authorized retry is requested.

The deployment executor shall not automatically modify authoritative Git desired state to conceal a failed release or unresolved discrepancy.

### 9.4 Unrecoverable Failure

If rollback fails, the executor shall:

- Record the failure.
- Preserve available diagnostic information.
- Report the environment's operational condition.
- Prevent uncontrolled recovery attempts.
- Require appropriate operator intervention.

An initial deployment without an available healthy release shall terminate safely rather than attempt an invalid rollback.

## 10. Environment Architecture

### 10.1 Staging

Staging provides the initial operational validation environment for authorized releases.

Staging contains independent:

- Application containers.
- Application networking.
- Database instance.
- Database credentials.
- Persistent application storage.
- Environment-specific configuration.

### 10.2 Simulated Production

Simulated production demonstrates controlled release promotion and operational management.

Production maintains equivalent logical component boundaries while remaining independent of staging application data and credentials.

### 10.3 Shared Infrastructure

Both environments operate on the same underlying physical host and Docker infrastructure.

Shared components include:

- Local execution infrastructure.
- Deployment automation tooling.
- Observability infrastructure.
- Physical compute, memory and storage resources.

Shared dependencies introduce common failure domains.

Logical isolation shall not be represented as independent host-level availability or security isolation.

## 11. Configuration and Secrets Architecture

Application configuration shall remain independent of application container artifacts.

Non-secret configuration shall be version-controlled and associated with identifiable revisions.

Secrets shall be provided through appropriate native platform capabilities and shall not be stored in:

- Public repository content.
- Container images.
- Application build artifacts.
- Operational logs.

Staging and production shall maintain separate credentials.

Configuration validation shall occur before deployment operations modify the environment.

Missing or invalid required configuration shall result in safe failure.

The specific local secret storage and injection mechanisms shall be established during feasibility verification.

## 12. Database Architecture

### 12.1 Database Isolation

Each application environment shall operate an independent PostgreSQL instance with dedicated credentials and persistent storage.

### 12.2 Schema Management

Database schema changes shall be version-controlled and executed through established migration tooling.

Automated releases shall maintain sufficient schema compatibility to support application rollback.

Schema changes incompatible with application rollback shall require separately planned and authorized operational procedures.

### 12.3 Backup Management

Database backup automation shall utilize PostgreSQL-native backup and restoration utilities.

Ansible and systemd shall support scheduled backup operations.

Backups shall be stored independently of active database volumes.

Backup frequency, retention and storage requirements shall be established through feasibility verification and recovery objectives.

### 12.4 Database Restoration

Database restoration is a separately authorized recovery operation.

Application rollback shall not automatically restore database backups.

Restoration procedures shall be validated through controlled recovery testing.

Local backups provide recovery from applicable application and database failures but do not guarantee protection against complete host or storage-device loss.

## 13. Observability Architecture

### 13.1 Metrics

Prometheus shall collect application and infrastructure metrics.

Application telemetry shall include:

- Request volume.
- Error rates.
- Request latency.
- Availability indicators.

Infrastructure telemetry shall include:

- Container CPU utilization.
- Container memory utilization.
- Relevant resource saturation indicators.

Environment identification shall be preserved throughout metrics collection and visualization.

### 13.2 Visualization

Grafana shall provide operational dashboards supporting:

- Environment-specific service health.
- Application performance.
- Infrastructure resource consumption.
- Operational investigation.
- Comparative performance evaluation.

### 13.3 Alerting

Prometheus alert rules and Alertmanager shall support actionable operational notifications.

Alerting shall address applicable conditions including:

- Application availability failures.
- Significant application errors.
- Deployment failures.
- Unresolved reconciliation discrepancies.

Alert thresholds and notification mechanisms shall be established through feasibility verification and operational baseline measurements.

### 13.4 Logging

Application logs shall use structured formatting and Docker-native logging capabilities.

Deployment automation diagnostics shall utilize journald and applicable persistent operational records.

Log retention shall account for available storage capacity.

Centralized log aggregation and distributed tracing are deliberately deferred.

### 13.5 Observability Lifecycle

Shared observability infrastructure shall operate independently of individual application deployment lifecycles.

Application deployment and rollback operations shall not unnecessarily restart monitoring infrastructure.

The shared observability environment remains subject to the underlying host failure domain.

## 14. Security Architecture

### 14.1 Security Validation

The proposed security toolchain includes:

| Technology | Intended Responsibility |
|---|---|
| SonarQube Cloud | Source code quality and applicable static security analysis |
| CodeQL | Static application security analysis |
| GitHub security capabilities | Repository-level security controls and applicable secret detection |
| Gitleaks | Alternative mandatory secret detection where native capabilities are insufficient |
| Dependabot | Dependency vulnerability notification and update assistance |
| Govulncheck | Go-specific vulnerability assessment |
| Trivy | Container vulnerability assessment and SBOM generation |
| Sigstore Cosign | Artifact signing and verification |
| GitHub Artifact Attestations | Verifiable build provenance |

Tool availability, integration compatibility and free-tier capabilities shall be verified before implementation.

Overlapping security tools shall be evaluated for meaningful complementary coverage rather than unnecessary duplication.

### 14.2 Artifact Trust

Deployment eligibility shall require verification of:

- Expected immutable artifact digest.
- Authorized artifact repository.
- Trusted build workflow or identity.
- Applicable cryptographic signature.
- Applicable build provenance.
- Correspondence with authorized desired state.

Verification failures shall prevent deployment without unnecessarily disrupting an existing healthy release.

### 14.3 Repository and Workflow Security

Repository and workflow security shall incorporate:

- Protected authoritative branches.
- Least-privilege workflow permissions.
- Controlled release authorization.
- Separation of build, publishing and production authorization capabilities where supported.
- Immutable third-party GitHub Action references.
- Protection of privileged credentials.
- Prevention of unintended recursive release workflows.

### 14.4 Runtime Security

Application runtime security shall incorporate:

- Non-root application execution.
- Restricted network exposure.
- Environment-specific credentials.
- Controlled access to operational interfaces.
- Appropriate container security configuration.

Exceptions shall require documented justification.

### 14.5 Security Governance

Security findings shall be evaluated according to the approved project security acceptance policy.

The architecture shall undergo periodic vulnerability reassessment and controlled maintenance.

Security automation provides risk reduction and evidence of validation, not a guarantee of vulnerability-free operation.

## 15. Testing Architecture

The project shall utilize complementary validation mechanisms.

| Validation Domain | Proposed Mechanism |
|---|---|
| Application unit testing | Go testing framework |
| Application integration testing | Go integration tests and httptest where appropriate |
| HTTP functional validation | Ansible uri and applicable Go tests |
| Automation validation | Ansible Lint and applicable syntax validation |
| Container configuration | Docker Compose configuration validation |
| Security validation | Approved security toolchain |
| Performance testing | Grafana k6 |
| Deployment recovery | Controlled failure scenarios |
| Database recovery | PostgreSQL backup and restoration testing |
| Observability | Controlled telemetry and alerting scenarios |

Critical operational and security controls shall undergo both positive and negative validation.

Acceptance criteria shall establish measurable success conditions and required evidence.

## 16. Engineering Measurement Architecture

### 16.1 Service Reliability

The project shall establish:

- Availability Service Level Indicators.
- Latency Service Level Indicators.
- Service Level Objectives.
- Recovery Point Objectives.
- Recovery Time Objectives.

Numeric targets shall be established through baseline measurements and operational requirements.

### 16.2 Software Delivery Performance

Operational records shall support measurement of:

- Deployment frequency.
- Change lead time.
- Change failure rate.
- Failed deployment recovery time.
- Deployment rework rate.

Measurement definitions and calculation methods shall be documented.

A dedicated analytics platform is not required.

### 16.3 Continuous Improvement

Operational measurements, controlled incidents and maintenance activities shall support evidence-driven engineering improvements.

Improvement claims shall include relevant baseline measurements, implemented changes and subsequent verification.

## 17. Resource Management

The architecture shall account for the limited resources of the local execution host.

Resource management considerations include:

- Concurrent container memory consumption.
- CPU utilization during builds and testing.
- Database storage consumption.
- Container image storage.
- Metrics retention.
- Logging retention.
- Backup storage.
- Scheduled operational workload overlap.

Resource budgets and execution schedules shall be established during feasibility verification.

Resource constraints shall not be addressed through unnecessary architectural expansion.

## 18. Architectural Limitations

The architecture intentionally operates within the following limitations:

- Single physical execution host.
- Shared Docker infrastructure.
- WSL2 availability dependencies.
- Shared observability infrastructure.
- Limited local computing resources.
- Local backup storage.
- Individual operational ownership.
- Simulated production environment.
- No external customer service-level commitments.

These limitations shall remain visible in project documentation and engineering evaluations.

## 19. Architectural Scope Control

The following capabilities are deliberately deferred:

- Kubernetes.
- Cloud infrastructure provisioning.
- Dedicated GitOps controllers.
- Dedicated secrets management platforms.
- Centralized log aggregation.
- Distributed tracing.
- Service mesh architecture.
- Multi-host high availability.
- Advanced deployment strategies.

Additional technologies shall require a demonstrated unmet requirement and documented architectural justification.

## 20. Pending Architectural Verification

The following items remain subject to feasibility verification:

- GitHub repository protection and authorization capabilities.
- GitHub Actions and security feature availability.
- Docker Hub artifact storage and distribution capabilities.
- Artifact signing and attestation compatibility.
- Local artifact verification mechanisms.
- Application source redistribution permissions.
- Application database migration compatibility.
- Ansible execution environment and module availability.
- systemd scheduling behavior within WSL2.
- Local secret management mechanisms.
- Observability resource consumption.
- Host resource budgets.
- Operational retention and scheduling policies.
- Baseline performance and recovery measurements.

Feasibility findings shall be documented separately and incorporated into the final architecture through controlled revisions.

## 21. Architectural Governance

This architecture shall be maintained alongside:

- Project requirements.
- Architectural decision records.
- Industry alignment review.
- Architectural addendums.
- Threat model.
- Feasibility report.
- Acceptance criteria.
- Risk register.

Implementation shall remain consistent with approved architectural decisions.

Necessary deviations shall be documented, justified and evaluated before adoption.

---

**Guiding principles:** Small scope. Complete lifecycle. Public deliverable. Genuine understanding. Industry alignment.
