# Horizon 01 — System Architecture

## 1. Scope

Horizon 01 demonstrates an end-to-end DevSecOps delivery pipeline using established industry technologies.

The existing Chirpy Go REST API serves as the application workload. Application modifications are limited to requirements supporting deployment, security and operational reliability.

The project operates locally within a simulated production environment.

## 2. System Architecture

### Component Responsibilities

| Component | Responsibility |
|---|---|
| GitHub | Source control and authorized release manifests |
| GitHub Actions | Automated integration, testing, security verification and artifact publication |
| Docker Hub | Container artifact storage and distribution |
| Docker and Compose | Application and infrastructure execution |
| Ansible | Deployment automation, validation and recovery |
| PostgreSQL | Persistent application data |
| Goose | Database schema migrations |
| Gitleaks | Automated secret detection |
| Govulncheck | Go dependency vulnerability analysis |
| SonarQube Cloud | Static analysis and quality gate enforcement |
| Trivy | Container vulnerability scanning |

### Execution Environment

The simulated production environment consists of:

- A Chirpy application container.
- A PostgreSQL database container with persistent storage.
- A Goose migration container executed during deployment.
- A Docker Compose network supporting service communication.
- External runtime configuration and credentials.

GitHub-hosted runners execute continuous integration independently of the local deployment environment.

## 3. Delivery Lifecycle

### Continuous Integration

GitHub Actions executes verification on pushes to main, pull requests targeting main, manual dispatch and a daily schedule.

The workflow uses a GitHub-hosted Ubuntu 24.04 runner with the Go version defined in `app/go.mod`.

Workflow token permissions are restricted to read-only repository access.

The pipeline executes the following sequence:

1. Repository checkout.
2. Automated secret detection.
3. Go environment setup.
4. Dependency vulnerability scanning.
5. Application compilation.
6. Automated testing and coverage generation.
7. Static code analysis and quality gate verification.
8. Chirpy and Goose container image builds.
9. Container vulnerability reporting and security gate enforcement.
10. Authorized container image publication.

Failed mandatory verification steps prevent subsequent publication.

### Container Image Publishing

Docker Hub serves as the container image registry.

- Both Chirpy and Goose images are published.
- Publication occurs only after all preceding CI verification and security gates pass.
- Publication occurs only on pushes to the main branch.
- Pull requests, scheduled scans and manual dispatch do not publish images.
- Both images are tagged using the full Git commit SHA.
- Verified images are published without rebuilding.
- Published image digests are recorded for deployment.

Registry authentication uses a dedicated Docker Hub access token with read and write permissions, without delete permission.

GitHub Actions configuration:

- `DOCKERHUB_USERNAME`: repository variable.
- `DOCKERHUB_TOKEN`: repository secret.

Registry authentication occurs only when publishing is authorized.

### Production Deployment

Production deployment requires explicit operator authorization through manual invocation of the Ansible playbook.

A version-controlled release manifest identifies the authorized release commit and both container images using their Docker Hub digests.

Ansible orchestrates deployment through Docker Compose:

1. Load the previous healthy release record, if available.
2. Pull the authorized container images.
3. Ensure PostgreSQL is healthy.
4. Execute database migrations.
5. Deploy Chirpy.
6. Verify application health.
7. Record the successfully deployed release.

Environment-specific configuration remains external to the container artifacts.

Artifact publication and production deployment authorization remain separate operations.

### Failure Recovery

Deployment failure triggers automatic rollback to the previous healthy application release when available.

The recovery process:

- Identifies the failed deployment task.
- Restores the previous healthy application image.
- Verifies application health.
- Reports the original deployment failure despite successful recovery.

The last known healthy release record is updated only after successful deployment verification.

Database storage is preserved. Automatic database restoration and migration reversal are excluded. Migrations must remain compatible with application rollback.

If no previous healthy release exists, or recovery verification fails, the deployment reports failure and requires operator intervention.

The candidate deployment health-check URL is configurable to support controlled failure demonstrations. Rollback verification uses the actual application health endpoint.

Scheduled deployment reconciliation is deferred.

## 4. Security

Security controls are integrated throughout the delivery lifecycle.

### Source and Pipeline Security

- Least-privilege workflow permissions.
- Separation of artifact publication and production authorization.
- Restricted use of privileged registry credentials.
- GitHub Actions dependencies pinned to full commit identifiers.
- External storage of runtime and pipeline secrets.

### Automated Secret Detection

Gitleaks provides mandatory automated secret detection within the continuous integration workflow.

Secret detection executes immediately after repository checkout, before Go setup, compilation and testing.

The checkout retrieves full Git history to support historical secret detection.

Detected secrets fail the workflow immediately. Diagnostic output redacts detected secret values.

False-positive exceptions require investigation and documented justification.

Confirmed exposed credentials must be revoked or rotated. Removing credentials from source code alone is insufficient.

### Automated Dependency Vulnerability Detection

Govulncheck provides mandatory Go vulnerability detection within the continuous integration workflow.

Vulnerability scanning executes after Go environment setup, before compilation and automated testing.

Reachable vulnerabilities block the workflow. Non-reachable dependency vulnerabilities are reported for investigation.

Scanner execution failures block the workflow.

The scanner version is pinned, and installation uses Go module checksum verification.

Each execution retrieves current vulnerability intelligence from the official Go vulnerability database.

Daily CI execution enables vulnerability reassessment without source code changes.

### Automated Static Code Analysis

SonarQube Cloud provides automated static code analysis and quality gate enforcement.

Analysis executes after successful compilation and automated testing.

The standard Sonar way quality gate is adopted. Quality gate failures, analysis failures and unavailable quality gate results block the workflow.

New-code quality criteria are applied without requiring unnecessary remediation of the existing application. Baseline security findings remain subject to review.

Go test coverage is generated during the existing test step and supplied to the analysis.

Analysis configuration is version-controlled through `sonar-project.properties`.

Authentication uses the `SONAR_TOKEN` repository secret.

The scanning action is pinned to a verified commit SHA.

### Container Image Vulnerability Scanning

Trivy scans both the Chirpy application image and the Goose migration image before publication.

- Critical vulnerabilities block publication.
- High vulnerabilities block publication under the implemented security gate.
- Medium, low and unknown severity findings are reported.
- Scanner execution failures block publication.

Any future high-severity exception requires explicit review and documented justification.

Only images that satisfy the scanning policy are eligible for publication to Docker Hub.

### Container and Runtime Security

Both application and migration images use multi-stage builds and statically compiled Go binaries.

Distroless runtime images minimize unnecessary operating system packages and executable components.

Runtime security controls include:

- Non-root execution using UID and GID 65532.
- Dropped Linux capabilities.
- Prevention of privilege escalation.
- Read-only container root filesystems.
- Application port exposure restricted to the local host.
- No published PostgreSQL host port.

Application and migration dependencies are resolved through version-controlled Go module manifests.

Deployment uses immutable image digest references rather than mutable image tags.

Secrets remain outside source control and container images. Required runtime configuration is supplied externally.

## 5. Operations

### Health Verification

Application availability is verified through the `/api/healthz` endpoint.

PostgreSQL readiness is verified through its container health check.

Running container identities and the persisted last known healthy release record support independent deployment and recovery verification.

### Logging and Troubleshooting

Docker Compose service logs and Ansible execution output provide operational troubleshooting information.

Centralized monitoring, structured logging infrastructure and automated alerting are deferred.

### Database Management

PostgreSQL maintains application data in persistent Docker storage.

Goose manages database schema migrations during deployment.

Application rollback preserves database storage and does not automatically reverse migrations.

Database backup and restoration remain future development objectives.

### Maintenance and Continuous Improvement

Daily CI execution provides recurring security reassessment.

Dependency maintenance, container image hardening, vulnerability remediation and controlled deployment recovery have been demonstrated.

Verification results and operational procedures are maintained in their respective documentation.

## 6. Constraints and Deferred Capabilities

The project operates within a single-host Windows and WSL2 environment using Docker Desktop.

Principal limitations include:

- Restricted available memory and computing resources.
- Shared host and Docker infrastructure.
- Dependence on WSL availability.
- A single simulated production environment.
- Individual operation with limited separation of responsibilities.

The following capabilities are deferred to subsequent Horizon projects:

- Independent staging environments and automated release promotion.
- Scheduled deployment reconciliation and advanced deployment state management.
- Monitoring, metrics, centralized logging and alerting.
- Automated database backup and verified restoration.
- SBOM generation, artifact signing and provenance verification.
- Additional security tooling and repository protection enforcement.
- Formal service reliability and delivery performance measurement.

Horizon 02 will extend the existing delivery pipeline with monitoring, observability and operational incident response.

Horizon 01 demonstrates industry-aligned engineering practices without claiming enterprise production readiness, formal compliance or high availability.

## Architectural Reference

The comprehensive architectural analysis and original decision records are preserved in the `reference/comprehensive-architecture` Git branch.

This document represents the implemented Horizon 01 architecture and identifies capabilities deferred to future development.
