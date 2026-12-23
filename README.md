# Horizon 01 — DevSecOps Lifecycle

## Project Overview

Horizon 01 demonstrates an end-to-end DevSecOps delivery pipeline using an existing Go REST API and established industry technologies.

The project integrates automated testing, security analysis, container artifact creation, registry publication, production deployment, health verification and automatic failure recovery.

## Engineering Objectives

- Implement an automated CI/CD pipeline with integrated security gates.
- Automate secret detection, dependency vulnerability scanning and static code analysis.
- Build and scan hardened, non-root container images.
- Publish verified, versioned container artifacts.
- Deploy explicitly authorized releases using immutable image digests.
- Automate database migrations and application deployment.
- Demonstrate automated failure detection, rollback and recovery verification.

## Guiding Principles

**Small scope. Complete lifecycle. Public deliverable. Genuine understanding. Industry alignment.**

Established technologies are preferred over custom implementations. Engineering complexity and documentation remain proportional to project requirements.

## Technology Stack

| Domain | Technologies |
|---|---|
| Application | Go |
| Version Control | Git, GitHub |
| CI/CD | GitHub Actions |
| Containerization | Docker, Docker Compose, Distroless |
| Artifact Registry | Docker Hub |
| Deployment Automation | Ansible |
| Database | PostgreSQL, Goose |
| Secret Detection | Gitleaks |
| Dependency Security | Govulncheck |
| Static Analysis | SonarQube Cloud |
| Container Security | Trivy |
| Testing and Verification | Go testing, HTTP health checks, Ansible |

## Engineering Results

- Successfully implemented and verified automated CI/CD security gates.
- Remediated 62 high and critical container vulnerability findings without scanner suppressions.
- Published both application and database migration images to Docker Hub.
- Successfully deployed an authorized release into a simulated production environment.
- Demonstrated automatic rollback following a controlled post-deployment health-check failure.
- Independently verified application recovery, restored image identity and preservation of deployment state.

## Published Container Artifacts

- [Chirpy application](https://hub.docker.com/r/tjtreem/horizon-01-chirpy)
- [Goose database migrations](https://hub.docker.com/r/tjtreem/horizon-01-migrations)

## Industry Alignment

The project is informed by NIST SSDF, NIST SP 800-204D, OWASP, SLSA, OpenGitOps, DORA, Google SRE practices and applicable CIS Benchmarks.

These references guide engineering decisions without implying formal compliance or certification.

## Project Documentation

| Document | Description |
|---|---|
| [Architecture](docs/architecture.md) | Requirements, design and architectural decisions |
| [Verification](docs/verification.md) | Feasibility findings, security remediation and verification results |
| [Operations](docs/operations.md) | Deployment and recovery procedures |

## Project Status

- [x] Stage 1 — Architecture and feasibility
- [x] Stage 2 — Implementation and verification
- [x] Production deployment demonstration
- [x] Controlled failure and automatic rollback demonstration
- [x] Final documentation and repository publication

## Scope and Limitations

The project operates locally on a single host using a simulated production environment.

Production releases are explicitly authorized and deployed through Ansible. Automated rollback restores the previous healthy application image without reversing database migrations.

The rollback demonstration uses a deliberately induced health-check failure rather than an application defect.

The project demonstrates professional engineering practices without claiming enterprise-scale availability, scalability or disaster resilience.

## Future Development

Subsequent Horizon projects will build upon this delivery pipeline.

Horizon 02 will focus on monitoring, observability, structured logging, alerting and operational incident response.

Additional capabilities, including automated staging promotion, scheduled deployment reconciliation, advanced supply chain security and database backup and recovery, remain future development objectives.

The original comprehensive architecture is preserved in the `reference/comprehensive-architecture` branch.

## Application Attribution and Licensing

Chirpy was authored by Timothy Treem as part of the Boot.dev backend development curriculum, with assistance from its instructional AI.

Applicable third-party licensing and notice requirements remain in effect.

## Author

Timothy Treem

Horizon Engineering Portfolio — Project 01