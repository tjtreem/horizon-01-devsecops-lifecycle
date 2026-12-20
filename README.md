# Horizon 01 — DevSecOps Lifecycle

## Project Overview

Horizon 01 demonstrates the complete DevSecOps lifecycle using an existing Go REST API and established industry technologies.

The project covers automated software integration, testing, security, artifact creation, deployment, observability, maintenance and failure recovery.

## Engineering Objectives

- Implement an automated CI/CD pipeline with integrated security.
- Build immutable, verifiable container artifacts.
- Automate staging deployments and explicitly authorize production releases.
- Implement declarative, pull-based deployment automation.
- Demonstrate automated failure detection and rollback.
- Establish monitoring, structured logging and alerting.
- Demonstrate database backup and recovery.
- Measure software delivery performance and service reliability.
- Demonstrate operational maintenance and continuous improvement.

## Guiding Principles

**Small scope. Complete lifecycle. Public deliverable. Genuine understanding. Industry alignment.**

Established technologies are preferred over custom implementations. Engineering complexity and documentation remain proportional to project requirements.

## Technology Stack

| Domain | Technologies |
|---|---|
| Application | Go |
| Version Control | Git, GitHub |
| CI/CD | GitHub Actions |
| Containerization | Docker, Docker Compose |
| Artifact Registry | Docker Hub |
| Deployment Automation | Ansible, systemd |
| Database | PostgreSQL, Goose |
| Observability | Prometheus, Grafana, Alertmanager, cAdvisor |
| Logging | Structured application logs, Docker, journald |
| Security | SonarQube Cloud, CodeQL, GitHub security capabilities, Dependabot, Govulncheck, Trivy |
| Supply Chain Security | Sigstore Cosign, SBOMs, GitHub Artifact Attestations |
| Testing | Go testing, Ansible Lint, Grafana k6 |

Technology selections remain subject to feasibility verification.

## Industry Alignment

The project is informed by NIST SSDF, NIST SP 800-204D, OWASP, SLSA, OpenGitOps, DORA, Google SRE practices and applicable CIS Benchmarks.

These references guide engineering decisions without implying formal compliance or certification.

## Project Documentation

| Document | Description |
|---|---|
| [Architecture](docs/architecture.md) | Requirements, design and architectural decisions |
| [Verification](docs/verification.md) | Feasibility findings and test results |
| [Operations](docs/operations.md) | Deployment, monitoring, maintenance and recovery |

## Project Status

- [ ] Stage 1 — Architecture and feasibility
- [ ] Stage 2 — Implementation and verification
- [ ] Operational demonstration and publication

## Scope and Limitations

The project operates locally on a single host with logically isolated staging and simulated production environments.

It demonstrates professional engineering practices without claiming enterprise-scale availability, scalability or disaster resilience.

## Application Attribution and Licensing

Chirpy was authored by Timothy Treem as part of the Boot.dev backend development curriculum, with assistance from its instructional AI.

Applicable third-party licenses and notices will be preserved. Project licensing will be established before application distribution.

## Author

Timothy Treem

Horizon Engineering Portfolio — Project 01
