# Horizon 01 — DevSecOps Lifecycle

## Project Overview

Horizon 01 is an end-to-end DevSecOps engineering project demonstrating the complete software delivery and operational lifecycle using established industry technologies and engineering practices.

The project utilizes an existing Go REST API to demonstrate automated integration, testing, secure artifact creation, controlled deployment, observability, operational maintenance, failure recovery and continuous improvement.

## Engineering Objectives

- Implement an automated CI/CD pipeline.
- Integrate security throughout the software delivery lifecycle.
- Build immutable, verifiable container artifacts.
- Automate staging deployments and explicitly authorize production releases.
- Implement declarative, pull-based deployment automation.
- Demonstrate automated failure detection and application rollback.
- Establish operational monitoring, structured logging and alerting.
- Implement database backup and recovery procedures.
- Measure software delivery performance and service reliability.
- Document architectural decisions, operational limitations and engineering outcomes.

## Guiding Principles

**Small scope. Complete lifecycle. Public deliverable. Genuine understanding. Industry alignment.**

Architectural decisions prioritize simplicity, maintainability, security, reliability and proportionate complexity. Established technologies are preferred over custom implementations wherever they adequately satisfy project requirements.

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

The project is informed by established industry standards, frameworks and engineering guidance, including:

- NIST Secure Software Development Framework (SSDF)
- NIST SP 800-204D
- OWASP SAMM and DevSecOps guidance
- Supply-chain Levels for Software Artifacts (SLSA)
- OpenGitOps principles
- DORA software delivery performance metrics
- Google Site Reliability Engineering practices
- Applicable CIS Benchmarks

These references inform architectural decisions and implementation requirements. The project does not claim formal certification or compliance.

## Project Documentation

| Document | Description |
|---|---|
| [Requirements](docs/requirements.md) | Functional and non-functional requirements |
| [Architecture](docs/architecture.md) | System architecture and component responsibilities |
| [Architecture Decisions](docs/architecture-decisions.md) | Architectural decision records |
| [Industry Alignment Review](docs/industry-alignment-review.md) | Assessment against established industry practices |
| [Architectural Addendum](docs/architectural-addendum-001.md) | Refinements resulting from architectural review |
| [Threat Model](docs/threat-model.md) | Security threats, trust boundaries and controls |
| [Feasibility Report](docs/feasibility-report.md) | Technology and resource feasibility verification |
| [Acceptance Criteria](docs/acceptance-criteria.md) | Measurable implementation requirements |
| [Risk Register](docs/risk-register.md) | Identified risks, mitigations and limitations |

## Project Status

**Current phase: Stage 1 — Architecture and Planning**

- [x] Foundational requirements
- [x] Technology selection
- [x] Industry alignment review
- [x] Architectural refinements
- [ ] Foundational documentation
- [ ] Technology feasibility verification
- [ ] Final architecture and acceptance criteria
- [ ] Implementation and verification
- [ ] Operational demonstration
- [ ] Project completion

## Scope and Limitations

The project operates within a local, single-host environment containing logically isolated staging and simulated production environments.

It demonstrates foundational professional engineering practices without claiming enterprise-scale availability, scalability or disaster resilience.

## Application Attribution and Licensing

Application source attribution, redistribution permissions and project licensing will be documented before application source code is incorporated into this repository.

## Author

Timothy Treem

Horizon Engineering Portfolio — Project 01
