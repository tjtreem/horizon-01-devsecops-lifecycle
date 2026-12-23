# Horizon 01 — System Architecture

## 1. Scope

Horizon 01 demonstrates the complete DevSecOps lifecycle using established industry technologies.

The existing Chirpy Go REST API serves as the application workload. Application modifications are limited to requirements supporting deployment, security, observability and operational reliability.

The project operates locally with logically isolated staging and simulated production environments.

## 2. System Architecture

### Component Responsibilities

| Component | Responsibility |
|---|---|
| GitHub | Source control, desired deployment state and release authorization |
| GitHub Actions | Automated integration, testing, security verification and artifact publication |
| Docker Hub | Container artifact storage and distribution |
| Docker and Compose | Application and infrastructure execution |
| Ansible | Deployment automation, validation and recovery |
| systemd | Scheduled deployment reconciliation and backup execution |
| PostgreSQL | Persistent application data |
| Goose | Database schema migrations |
| Prometheus | Metrics collection |
| Grafana | Operational visualization |
| Alertmanager | Alert management |
| cAdvisor | Container resource monitoring |
| Docker and journald | Application and infrastructure logging |

### Environment Isolation

Staging and production maintain separate:

- Application containers.
- Docker networks.
- Runtime configuration and credentials.
- PostgreSQL instances.
- Persistent database volumes.

Both environments share the underlying host and independently operated monitoring infrastructure.

## 3. Delivery Lifecycle

### Continuous Integration

GitHub Actions validates application changes through automated builds, tests and security checks.

Successful release workflows produce an immutable container artifact, generate a software bill of materials (SBOM), establish artifact provenance and publish the artifact to Docker Hub.

Artifacts are identified by digest rather than relying on mutable tags.

### Continuous Deployment and Delivery

Staging uses continuous deployment following successful pipeline validation.

Production uses continuous delivery with explicit human authorization before automated deployment.

The same validated artifact is promoted between environments without rebuilding. Environment-specific configuration remains external to the artifact.

### Deployment Reconciliation

Git is the authoritative source of desired deployment state.

A local Ansible executor periodically retrieves and validates authorized deployment information through outbound connections. systemd provides scheduled execution and supports manual invocation.

Deployment automation must:

- Verify artifact identity and authenticity before deployment.
- Compare desired and actual deployment state.
- Prevent concurrent deployment operations.
- Apply changes idempotently.
- Validate application health and functionality.
- Maintain deployment and recovery records.

Retrieved deployment information is treated as data. It must not authorize arbitrary execution of remotely supplied commands.

### Failure Recovery

Failed post-deployment validation triggers automatic rollback to the last known healthy release when available.

Recovery must be validated and the original deployment failure reported, even when rollback succeeds.

Failed desired releases must not be retried automatically without a revised desired state or explicit authorization.

If no healthy release exists, or rollback fails, the deployment must fail safely and report the condition.

### Initial Continuous Integration

GitHub Actions executes application verification on pushes
to main, pull requests targeting main and manual dispatch.

The initial workflow uses a GitHub-hosted Ubuntu 24.04
runner with the Go version defined in app/go.mod.

Workflow token permissions are restricted to read-only
repository access.

Application compilation and existing automated tests execute
sequentially. Failure of either step fails the workflow.

Required CI status checks will be configured after successful
workflow implementation and verification.

Container builds, automated security gates and artifact
publication will be introduced incrementally.

### Container Image Publishing

Docker Hub serves as the container image registry.

- Publish both Chirpy and Goose container images.
- Publish only after all preceding CI verification and
  security gates pass.
- Publish only on pushes to the main branch.
- Pull requests and scheduled scans do not publish images.
- Tag both images using the full Git commit SHA.
- Publish the verified images without rebuilding them.
- Record the published image digests for deployment.

Registry authentication uses a dedicated Docker Hub access
token with read and write permissions, without delete
permission.

GitHub Actions configuration:

- DOCKERHUB_USERNAME: repository variable.
- DOCKERHUB_TOKEN: repository secret.

Registry authentication occurs only when publishing is
authorized. Credentials must not appear in source control
or workflow logs.

### Initial Production Deployment

Production deployment requires explicit operator authorization
through manual invocation of the Ansible playbook.

A version-controlled release manifest identifies the authorized
Chirpy and Goose images using their Docker Hub digests.

Ansible orchestrates deployment through Docker Compose:

1. Record the previous healthy release, if available.
2. Pull the authorized container images.
3. Verify PostgreSQL readiness.
4. Execute database migrations.
5. Deploy Chirpy.
6. Verify application health.

Deployment failure triggers rollback to the previous healthy
application release when available. Recovery must be verified,
and the original deployment failure must be reported.

Database storage is preserved. Automatic database restoration
and migration reversal are excluded. Migrations must remain
compatible with application rollback.

If no previous healthy release exists, report the deployment
failure without claiming successful recovery.

Scheduled reconciliation is deferred beyond this initial
deployment demonstration.

## 4. Security

Security controls are integrated throughout the delivery lifecycle.

### Source and Pipeline Security

- Repository protections and required validation checks.
- Least-privilege workflow permissions.
- Separation of artifact publication and production authorization.
- No exposure of privileged credentials to untrusted workflows.
- GitHub Actions dependencies pinned to full commit identifiers.

### Automated Security Verification

| Technology | Responsibility |
|---|---|
| SonarQube Cloud | Code quality and security analysis |
| CodeQL | Static security analysis |
| GitHub secret protection or Gitleaks | Secret detection |
| Dependabot | Dependency monitoring |
| Govulncheck | Go vulnerability analysis |
| Trivy | Container vulnerability scanning and SBOM generation |
| GitHub Artifact Attestations | Artifact provenance |
| Sigstore Cosign | Artifact signing and verification |

Critical findings block release. High-severity findings block release unless explicitly reviewed and accepted. Medium and low findings are reported and tracked.

Detected secrets block release independently of vulnerability severity.

### Runtime Security

Application containers operate with least privilege and non-root execution where supported.

Network access is restricted to necessary communication paths.

Secrets remain outside source control, container images and logs. Missing or invalid required configuration prevents successful deployment.

Deployment automation verifies artifact digest, signature, provenance and authorized identity before execution.

### Automated Secret Detection

Gitleaks provides mandatory automated secret detection
within the continuous integration workflow.

Secret detection executes immediately after repository
checkout, before Go setup, compilation and testing.

The checkout retrieves full Git history to support
historical secret detection.

Detected secrets fail the workflow immediately.
Diagnostic output redacts detected secret values.

False-positive exceptions require investigation and
documented justification.

Confirmed exposed credentials must be revoked or rotated.
Removing credentials from source code alone is insufficient.

### Automated Dependency Vulnerability Detection

Govulncheck provides mandatory Go vulnerability detection
within the continuous integration workflow.

Vulnerability scanning executes after Go environment setup,
before compilation and automated testing.

Reachable vulnerabilities block the workflow.
Non-reachable dependency vulnerabilities are reported
for investigation and remediation.

Scanner execution failures block the workflow.

The scanner version is pinned and installation uses Go
module checksum verification.

Each execution retrieves current vulnerability intelligence
from the official Go vulnerability database.

Continuous integration executes daily in addition to
existing event-driven triggers, enabling vulnerability
reassessment without source code changes.

Confirmed findings require investigation, remediation
and verification before release.

### Automated Static Code Analysis

SonarQube Cloud provides automated static code analysis
and quality gate enforcement within the existing
continuous integration workflow.

Analysis executes after successful compilation and
automated testing.

The standard Sonar way quality gate is adopted.
Quality gate failures, analysis failures and unavailable
quality gate results block the workflow.

New-code quality criteria are applied without requiring
unnecessary remediation of the existing application.
Baseline security findings remain subject to review.

Go test coverage is generated during the existing
test step and supplied to the analysis.

Analysis configuration is version-controlled through
sonar-project.properties.

Authentication uses the SONAR_TOKEN repository secret.
Credentials must not appear in source code,
configuration files or execution logs.

The scanning action is pinned to a verified commit SHA.

### Container Image Vulnerability Scanning

Trivy scans both the Chirpy application image and the
Goose migration image in GitHub Actions before publication.

Critical vulnerabilities block publication. High vulnerabilities
block publication unless explicitly accepted and documented.
Medium, low and unknown severity findings are reported.

Scanner execution failures block publication.

Only images that satisfy the scanning policy are eligible
for publication to Docker Hub.

## 5. Operations

### Observability

Prometheus, Grafana, Alertmanager and cAdvisor provide shared operational monitoring with environment-specific identification.

Monitoring covers:

- Application availability.
- Request volume, errors and latency.
- Container CPU and memory utilization.
- Deployment and recovery outcomes.

Structured application logs and system logs support troubleshooting through Docker and journald.

Alerting identifies service failures and significant operational degradation.

### Database Management

Each environment maintains an independent PostgreSQL instance and persistent storage.

Goose manages schema migrations. Migrations must preserve compatibility with application rollback requirements.

Database backups and recovery use PostgreSQL-native utilities, with automated backup execution and verified restoration.

Backups are stored separately from active database volumes.

Database restoration requires explicit authorization and is not automatically performed during application rollback.

### Maintenance and Continuous Improvement

The project demonstrates:

- Dependency or container base-image maintenance.
- A controlled operational failure and recovery.
- Database backup and restoration.
- An improvement informed by observed engineering results.

Service reliability and delivery performance are measured using actual operational evidence. Targets are established from project requirements and observed baselines.

Verification results and operational procedures are maintained in their respective documentation.

## 6. Constraints

The project operates within a single-host Windows and WSL2 environment using Docker Desktop.

Principal limitations include:

- Restricted available memory and computing resources.
- Shared host and Docker infrastructure.
- Dependence on WSL availability.
- Shared monitoring infrastructure.
- Local backups that do not protect against complete host loss.
- Individual operation with limited separation of responsibilities.

Resource consumption, retention periods and execution schedules must remain appropriate for the available environment.

Technology capabilities and service entitlements remain subject to practical feasibility verification.

The project demonstrates industry-aligned engineering practices without claiming enterprise production readiness, formal compliance or high availability.

## Architectural Reference

The comprehensive architectural analysis and original decision records are preserved in the `reference/comprehensive-architecture` Git branch.

This document serves as the active architectural reference for Horizon 01 implementation.
