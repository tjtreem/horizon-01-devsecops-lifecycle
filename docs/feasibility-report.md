# Technology Feasibility Report

**Project:** Horizon 01 — DevSecOps Lifecycle\
**Date:** December 19, 2026\
**Status:** Verification pending

## 1. Purpose

This document establishes the technology feasibility verification plan and records the findings necessary to finalize the Horizon 01 architecture.

Feasibility verification shall determine whether the approved technologies can satisfy established project requirements within the available technical, financial and operational constraints.

## 2. Verification Principles

- Verify capabilities rather than assume compatibility.
- Use official technology documentation where applicable.
- Conduct focused practical experiments where documentation alone is insufficient.
- Record actual technology versions and environmental conditions.
- Evaluate resource consumption using measured results.
- Identify applicable licensing, usage and financial limitations.
- Avoid unnecessary implementation during feasibility verification.
- Preserve reproducible evidence.
- Document architectural revisions when required.

Successful installation alone does not establish technology feasibility.

## 3. Assessment Classifications

| Status | Definition |
|---|---|
| Pending | Verification has not been completed. |
| In progress | Verification activities have commenced. |
| Feasible | Available evidence establishes suitability for the intended requirements. |
| Conditionally feasible | Suitability depends on documented conditions or limitations. |
| Not feasible | Available evidence establishes that the technology cannot adequately satisfy the intended requirements within project constraints. |
| Superseded | The assessment has been replaced by an approved architectural revision. |

## 4. Execution Environment

### 4.1 Host Environment

| Attribute | Current understanding |
|---|---|
| Physical host | Lenovo laptop |
| Processor | AMD Ryzen 5 5500U |
| Host operating system | Windows |
| Linux execution environment | WSL2 |
| Linux distribution | Ubuntu 24.04 |
| Container infrastructure | Docker Desktop with WSL integration |
| Available memory | Measurement pending |
| Available storage | Measurement pending |
| Concurrent workload capacity | Measurement pending |

Previously established environment information shall be independently confirmed before being used as feasibility evidence.

### 4.2 Resource Baseline

| Measurement | Result |
|---|---|
| Host available memory | Pending |
| WSL2 allocated memory | Pending |
| WSL2 baseline memory consumption | Pending |
| Available swap | Pending |
| Available storage | Pending |
| Existing container resource consumption | Pending |
| Baseline CPU utilization | Pending |

Existing workloads shall not be removed or modified without explicit authorization.

## 5. Feasibility Assessment Register

| ID | Assessment | Status |
|---|---|---|
| FV-001 | Host and WSL2 execution environment | Pending |
| FV-002 | Application licensing and redistribution | Pending |
| FV-003 | Application operational compatibility | Pending |
| FV-004 | GitHub repository governance | Pending |
| FV-005 | GitHub Actions | Pending |
| FV-006 | Docker and Docker Compose | Pending |
| FV-007 | Docker Hub | Pending |
| FV-008 | Ansible | Pending |
| FV-009 | systemd | Pending |
| FV-010 | Desired-state authorization and reconciliation | Pending |
| FV-011 | Configuration and secrets management | Pending |
| FV-012 | PostgreSQL and Goose | Pending |
| FV-013 | Database backup and restoration | Pending |
| FV-014 | SonarQube Cloud | Pending |
| FV-015 | CodeQL | Pending |
| FV-016 | Secret detection | Pending |
| FV-017 | Dependabot and Govulncheck | Pending |
| FV-018 | Trivy | Pending |
| FV-019 | GitHub Artifact Attestations | Pending |
| FV-020 | Sigstore Cosign | Pending |
| FV-021 | Prometheus | Pending |
| FV-022 | Grafana | Pending |
| FV-023 | Alertmanager | Pending |
| FV-024 | cAdvisor | Pending |
| FV-025 | Docker logging and journald | Pending |
| FV-026 | Application and infrastructure testing | Pending |
| FV-027 | Grafana k6 | Pending |
| FV-028 | Integrated resource capacity | Pending |

## 6. Assessment Requirements

### FV-001 — Host and WSL2 Execution Environment

**Objective:** Establish the technical and resource characteristics of the local execution environment.

**Verification requirements:**

- Confirm operating system and distribution versions.
- Confirm processor and memory availability.
- Measure available storage and swap.
- Confirm WSL2 operational configuration.
- Identify existing workloads and resource consumption.
- Confirm required networking and outbound connectivity.

**Evidence:** Environment inventory and resource baseline measurements.

### FV-002 — Application Licensing and Redistribution

**Objective:** Establish whether the existing Go REST API may be incorporated into a public portfolio repository.

**Verification requirements:**

- Identify the original application source and instructional materials.
- Review applicable licensing and redistribution terms.
- Identify required attribution.
- Determine appropriate licensing for original Horizon project contributions.
- Document any restrictions affecting public source publication.

**Evidence:** Documented licensing determination and attribution requirements.

Application source shall not be incorporated into the public repository until redistribution permissions are established.

### FV-003 — Application Operational Compatibility

**Objective:** Establish the existing application's suitability as the operational workload.

**Verification requirements:**

- Identify application dependencies and Go version requirements.
- Review application configuration mechanisms.
- Identify database and migration dependencies.
- Identify existing test coverage.
- Identify available application health and functional interfaces.
- Determine necessary operational instrumentation.
- Identify modifications required for containerized execution.

**Evidence:** Application compatibility assessment and documented operational requirements.

### FV-004 — GitHub Repository Governance

**Objective:** Establish available repository protection and authorization capabilities.

**Verification requirements:**

- Verify applicable public repository protection features.
- Evaluate required status checks.
- Evaluate branch protection and ruleset capabilities.
- Evaluate production authorization mechanisms.
- Evaluate individual-operator approval limitations.
- Identify applicable account or plan restrictions.

**Evidence:** Repository governance capability assessment.

### FV-005 — GitHub Actions

**Objective:** Establish hosted CI/CD feasibility.

**Verification requirements:**

- Verify hosted runner availability.
- Identify applicable usage and financial limitations.
- Confirm Go application build and testing support.
- Confirm container build and publishing support.
- Evaluate workflow permission controls.
- Evaluate workflow trigger and path filtering capabilities.
- Evaluate credential handling and release authorization mechanisms.

**Evidence:** Documented capability assessment and focused workflow validation where necessary.

### FV-006 — Docker and Docker Compose

**Objective:** Establish containerization and local environment management feasibility.

**Verification requirements:**

- Confirm Docker Engine and Compose versions.
- Verify container execution through WSL2.
- Verify applicable network and volume isolation.
- Verify immutable digest-based image retrieval.
- Evaluate non-root container execution.
- Evaluate resource limits and logging configuration.
- Confirm declarative configuration validation capabilities.

**Evidence:** Version inventory and controlled container infrastructure experiments.

### FV-007 — Docker Hub

**Objective:** Establish container artifact distribution feasibility.

**Verification requirements:**

- Confirm account availability.
- Identify applicable registry usage and storage limitations.
- Evaluate authentication and publishing permissions.
- Confirm immutable digest-based artifact retrieval.
- Evaluate signature and attestation storage compatibility.
- Identify artifact retention considerations.

**Evidence:** Registry capability assessment and controlled artifact lifecycle verification.

### FV-008 — Ansible

**Objective:** Establish local deployment and operational automation feasibility.

**Verification requirements:**

- Confirm supported installation method.
- Identify required Ansible collections.
- Evaluate Docker and Docker Compose module availability.
- Evaluate HTTP validation capabilities.
- Evaluate idempotent operation support.
- Evaluate error handling and recovery capabilities.
- Evaluate compatibility with local execution permissions.

**Evidence:** Version inventory and focused automation experiments.

### FV-009 — systemd

**Objective:** Establish reliable local scheduling and service execution.

**Verification requirements:**

- Confirm systemd availability within WSL2.
- Verify service and timer execution.
- Verify authorized manual invocation.
- Verify journald diagnostic accessibility.
- Evaluate scheduling behavior when WSL2 is stopped or restarted.
- Identify host availability limitations.

**Evidence:** Controlled service and timer execution results.

### FV-010 — Desired-State Authorization and Reconciliation

**Objective:** Establish feasibility of Git-authoritative, pull-based deployment reconciliation.

**Verification requirements:**

- Evaluate authorized desired-state retrieval.
- Evaluate desired-state validation mechanisms.
- Evaluate separation of trusted automation and retrieved data.
- Evaluate concurrency controls.
- Evaluate persistent operational state management.
- Evaluate failed-state suppression mechanisms.
- Evaluate interruption recovery requirements.

**Evidence:** Documented reconciliation feasibility assessment and focused experiments.

### FV-011 — Configuration and Secrets Management

**Objective:** Establish secure environment-specific configuration management.

**Verification requirements:**

- Evaluate native GitHub credential management.
- Evaluate local secret storage and injection mechanisms.
- Evaluate Docker Compose secret capabilities.
- Evaluate environment-specific credential isolation.
- Evaluate configuration validation mechanisms.
- Identify credential exposure risks and required mitigations.

**Evidence:** Selected configuration and credential management approach with documented limitations.

### FV-012 — PostgreSQL and Goose

**Objective:** Establish database and schema management compatibility.

**Verification requirements:**

- Confirm applicable PostgreSQL version requirements.
- Confirm existing application migration tooling.
- Evaluate Goose compatibility.
- Evaluate independent database instances and persistent storage.
- Evaluate migration execution requirements.
- Evaluate application rollback compatibility.

**Evidence:** Database compatibility assessment and controlled migration verification.

### FV-013 — Database Backup and Restoration

**Objective:** Establish practical database backup and recovery capability.

**Verification requirements:**

- Confirm pg_dump and pg_restore availability.
- Evaluate backup storage requirements.
- Verify controlled backup creation.
- Verify restoration into an isolated test database.
- Evaluate backup scheduling compatibility.
- Identify preliminary recovery duration and storage requirements.

**Evidence:** Backup and restoration results with measured recovery characteristics.

### FV-014 — SonarQube Cloud

**Objective:** Establish source code quality and static security analysis feasibility.

**Verification requirements:**

- Confirm account and project availability.
- Verify applicable public repository and free-tier capabilities.
- Confirm Go language support.
- Evaluate GitHub Actions integration.
- Evaluate quality gate and security finding accessibility.
- Identify limitations affecting mandatory release validation.

**Evidence:** Service capability assessment and controlled analysis results where applicable.

### FV-015 — CodeQL

**Objective:** Establish static application security analysis feasibility.

**Verification requirements:**

- Confirm applicable public repository availability.
- Confirm Go language support.
- Evaluate workflow integration.
- Evaluate security finding accessibility.
- Evaluate mandatory release gate integration.

**Evidence:** Capability assessment and controlled analysis results.

### FV-016 — Secret Detection

**Objective:** Establish reliable mandatory secret detection.

**Verification requirements:**

- Evaluate applicable GitHub-native secret detection capabilities.
- Determine whether native capabilities satisfy mandatory release gate requirements.
- Evaluate Gitleaks where additional coverage is necessary.
- Verify detection using synthetic secret test fixtures.
- Verify failure behavior when a detectable secret is present.

**Evidence:** Selected secret detection approach and positive and negative validation results.

### FV-017 — Dependabot and Govulncheck

**Objective:** Establish Go dependency vulnerability management capabilities.

**Verification requirements:**

- Confirm Dependabot support for relevant project dependencies.
- Evaluate dependency notification and update capabilities.
- Confirm Govulncheck compatibility.
- Evaluate automated vulnerability validation.
- Determine how findings participate in the approved security acceptance policy.

**Evidence:** Dependency security capability assessment and controlled validation results.

### FV-018 — Trivy

**Objective:** Establish container vulnerability assessment and SBOM generation feasibility.

**Verification requirements:**

- Confirm container image scanning capabilities.
- Evaluate supported vulnerability severity filtering.
- Evaluate mandatory release gate integration.
- Confirm supported SBOM output formats.
- Evaluate scanning resource consumption and execution requirements.

**Evidence:** Controlled container scan and SBOM generation results.

### FV-019 — GitHub Artifact Attestations

**Objective:** Establish verifiable build provenance feasibility.

**Verification requirements:**

- Confirm applicable repository and account eligibility.
- Evaluate required workflow permissions.
- Confirm container artifact attestation support.
- Evaluate Docker Hub compatibility.
- Evaluate local provenance verification mechanisms.
- Identify applicable usage limitations.

**Evidence:** Provenance generation and verification results.

### FV-020 — Sigstore Cosign

**Objective:** Establish artifact signing and trusted identity verification feasibility.

**Verification requirements:**

- Confirm supported signing and verification mechanisms.
- Evaluate GitHub Actions integration.
- Evaluate registry compatibility.
- Verify expected digest and trusted build identity.
- Evaluate rejection of unauthorized or unsigned artifacts.
- Evaluate compatibility with applicable provenance verification.

**Evidence:** Controlled signing and verification results.

### FV-021 — Prometheus

**Objective:** Establish application and infrastructure metrics collection feasibility.

**Verification requirements:**

- Evaluate application instrumentation requirements.
- Verify metrics collection capabilities.
- Evaluate environment-specific labeling.
- Evaluate alert rule capabilities.
- Measure baseline resource consumption.
- Evaluate metrics retention requirements.

**Evidence:** Controlled metrics collection results and resource measurements.

### FV-022 — Grafana

**Objective:** Establish operational visualization feasibility.

**Verification requirements:**

- Verify Prometheus data source integration.
- Evaluate environment-specific dashboards.
- Evaluate dashboard configuration management.
- Evaluate access restrictions.
- Measure baseline resource consumption.

**Evidence:** Controlled dashboard demonstration and resource measurements.

### FV-023 — Alertmanager

**Objective:** Establish actionable operational alerting feasibility.

**Verification requirements:**

- Confirm Prometheus alert integration.
- Evaluate alert routing and grouping.
- Evaluate suitable notification mechanisms.
- Verify controlled alert generation and resolution.
- Measure baseline resource consumption.

**Evidence:** Controlled alert lifecycle results.

### FV-024 — cAdvisor

**Objective:** Establish container resource telemetry feasibility.

**Verification requirements:**

- Evaluate compatibility with Docker Desktop and WSL2.
- Confirm required container metrics availability.
- Evaluate required host access and runtime privileges.
- Evaluate Prometheus integration.
- Measure resource consumption.
- Identify security implications of required infrastructure access.

**Evidence:** Container telemetry results and documented privilege requirements.

### FV-025 — Docker Logging and journald

**Objective:** Establish foundational structured logging and diagnostic retention.

**Verification requirements:**

- Verify application log capture.
- Evaluate structured log accessibility.
- Evaluate Docker logging configuration and rotation.
- Verify systemd execution diagnostics.
- Evaluate journald retention capabilities.
- Identify storage and credential exposure considerations.

**Evidence:** Controlled logging results and preliminary retention assessment.

### FV-026 — Application and Infrastructure Testing

**Objective:** Establish the selected testing and validation toolchain.

**Verification requirements:**

- Confirm Go testing compatibility.
- Evaluate net/http and httptest applicability.
- Verify Ansible uri capabilities.
- Confirm Ansible Lint compatibility.
- Confirm Docker Compose configuration validation.
- Evaluate reproducible test execution.

**Evidence:** Representative test and configuration validation results.

### FV-027 — Grafana k6

**Objective:** Establish controlled application performance testing feasibility.

**Verification requirements:**

- Confirm supported execution methods.
- Evaluate representative HTTP workload generation.
- Verify latency, request and error measurements.
- Evaluate threshold configuration.
- Measure testing resource consumption.
- Identify safe workload limits.

**Evidence:** Controlled performance test results.

### FV-028 — Integrated Resource Capacity

**Objective:** Establish whether the complete proposed local infrastructure can operate within available host resources.

**Verification requirements:**

- Measure combined staging and production resource consumption.
- Measure shared observability resource consumption.
- Evaluate concurrent deployment and backup operations.
- Evaluate controlled performance testing overhead.
- Establish preliminary memory, CPU and storage budgets.
- Evaluate metrics and logging retention.
- Identify operational scheduling constraints.

**Evidence:** Integrated resource measurements and documented operating budgets.

## 7. Verification Sequence

Feasibility activities shall proceed in dependency-aware groups.

| Group | Assessment area | Assessment IDs |
|---|---|---|
| 1 | Environment and application prerequisites | FV-001 through FV-003 |
| 2 | Repository, CI/CD and container distribution | FV-004 through FV-007 |
| 3 | Deployment automation and configuration | FV-008 through FV-011 |
| 4 | Database management and recovery | FV-012 through FV-013 |
| 5 | Security and supply chain capabilities | FV-014 through FV-020 |
| 6 | Observability and logging | FV-021 through FV-025 |
| 7 | Testing and integrated capacity | FV-026 through FV-028 |

The sequence may be adjusted where technical dependencies or feasibility findings justify doing so.

Independent assessments may be combined where a single experiment provides sufficient evidence for multiple requirements.

## 8. Feasibility Evidence Record

Each completed assessment shall document:

| Field | Description |
|---|---|
| Assessment ID | Corresponding feasibility assessment |
| Verification date | Date of completed verification |
| Technology version | Actual version or applicable service capability |
| Environment | Relevant execution conditions |
| Verification method | Documentation review or practical experiment |
| Observed result | Actual findings |
| Evidence | Relevant command output, measurements or references |
| Limitations | Identified constraints or unresolved concerns |
| Architectural impact | Required changes, if applicable |
| Final status | Resulting feasibility classification |

Sensitive information shall be excluded from publicly recorded evidence.

## 9. Architectural Revision Procedure

When feasibility verification identifies an unsatisfied requirement:

1. Document the observed limitation.
2. Identify the affected requirement and architectural decision.
3. Evaluate proportionate alternatives.
4. Determine whether configuration changes or architectural revisions are necessary.
5. Obtain explicit acceptance of the proposed revision.
6. Update affected architectural documentation.
7. Repeat applicable feasibility verification.

Technology substitution shall not occur without documented justification.

## 10. Feasibility Completion Criteria

Stage 1 feasibility verification shall be considered complete when:

- Mandatory technology capabilities have been evaluated.
- Application redistribution permissions have been established.
- Applicable service usage and financial limitations have been identified.
- Critical security and deployment mechanisms have been demonstrated or otherwise adequately verified.
- Local resource constraints have been evaluated.
- Unresolved feasibility limitations have documented dispositions.
- Necessary architectural revisions have been accepted.
- Remaining implementation-dependent measurements are explicitly identified.
- Final implementation acceptance criteria have been established.

Feasibility verification does not replace implementation acceptance testing.

## 11. Current Assessment

| Classification | Count |
|---|---|
| Pending | 28 |
| In progress | 0 |
| Feasible | 0 |
| Conditionally feasible | 0 |
| Not feasible | 0 |
| Superseded | 0 |

**Overall feasibility status:** Not yet established.

No technology feasibility conclusions are asserted at this stage.

---

**Guiding principles:** Small scope. Complete lifecycle. Public deliverable. Genuine understanding. Industry alignment.

## Feasibility Assessment Results

### FV-001 — Host and WSL2 Execution Environment

**Assessment date:** December 20, 2026
**Status:** Conditionally Feasible
**Verification method:** Read-only environment inspection, resource sampling, service diagnostics and outbound HTTPS connectivity checks.

#### Verified Environment

| Component | Observed Result |
|---|---|
| Linux distribution | Ubuntu 24.04.2 LTS |
| Linux kernel | 6.6.87.2-microsoft-standard-WSL2 |
| Architecture | x86_64 |
| Processor | AMD Ryzen 5 5500U |
| CPU topology | 6 cores, 12 logical processors |
| Virtualization | Microsoft hypervisor, AMD-V |
| WSL version | 2 |
| Docker Engine | 29.10.2 |
| Docker Desktop | 4.103.0 |
| Docker API | 1.57 |
| Docker Compose | v5.8.1 |
| systemd | 255.4-1ubuntu8.18 |
| systemd initialization | PID 1 |
| systemd configuration | Explicitly enabled |

#### Resource Baseline

| Resource | Observed Result |
|---|---|
| Windows visible physical memory | 5.84 GiB |
| Windows available physical memory | Approximately 754 MiB |
| WSL2 total memory | 2.8 GiB |
| WSL2 available memory | 1.3 GiB |
| WSL2 swap capacity | 1.0 GiB |
| WSL2 swap utilization | Approximately 294–297 MiB |
| Windows C: drive capacity | 237 GiB |
| Windows C: drive available storage | 79 GiB |
| WSL2 virtual filesystem capacity | 1,007 GiB |
| WSL2 virtual filesystem available storage | 942 GiB |
| Observed CPU idle | 98–99% |
| Observed I/O wait | 0% |
| Observed interval swap activity | None |

Virtual filesystem capacity must not be interpreted as available physical storage. Windows and WSL2 memory measurements are not additive.

Resource measurements represent point-in-time observations and do not establish peak or sustained workload capacity.

#### Existing Container Workloads

| Workload | State | Reported Memory | CPU |
|---|---|---:|---:|
| floci-feasibility | Running, healthy | 42.73 MiB | 7.30% |
| agc-postgres | Running | 13.14 MiB | 0.19% |

Docker reported 24 existing containers, of which two were running. Combined reported memory consumption of active containers was 55.87 MiB.

Docker storage measurements:

- Images: 6.257 GB.
- Containers: 4.17 MB.
- Local volumes: 1.963 GB.
- Build cache: 1.526 GB.

Existing workloads and stored resources were preserved without modification.

#### Service Management Finding

The systemd operational state was reported as degraded.

Diagnostic inspection identified one failed unit, `postfix@-.service`, caused by the absence of `/etc/postfix/main.cf`.

Postfix is not a direct dependency of the proposed architecture. No corrective action was performed. Independent verification of systemd service execution, timer scheduling and recovery remains assigned to FV-009.

#### External Connectivity

| Endpoint | Observed Response | Disposition |
|---|---|---|
| https://github.com | HTTP/2 200 | Connectivity verified |
| https://registry-1.docker.io/v2/ | HTTP/2 401 | Connectivity verified; authentication required |

These observations establish outbound HTTPS connectivity but do not establish authenticated access or artifact lifecycle capabilities.

#### Verification Evidence

Commands executed:

```bash
cat /etc/os-release
uname -r
lscpu
free -h
df -h /
docker context show
docker version
docker compose version
docker ps -a
docker stats --no-stream
docker system df
df -h /mnt/c
vmstat 1 5
powershell.exe -NoProfile -Command 'Get-CimInstance Win32_OperatingSystem | Select-Object TotalVisibleMemorySize,FreePhysicalMemory'
ps -p 1 -o comm=
systemctl --version
systemctl is-system-running
systemctl --failed
systemctl status postfix@-.service --no-pager
journalctl -u postfix@-.service -n 30 --no-pager
wsl.exe --list --verbose
cat /etc/wsl.conf
curl -I --max-time 15 https://github.com
curl -I --max-time 15 https://registry-1.docker.io/v2/
```

#### Limitations and Conditions

- Physical host memory remains the primary anticipated resource constraint.
- Integrated staging, production and observability workload capacity remains unverified.
- Resource limits, telemetry retention and workload scheduling must be established through measurement.
- Computationally expensive CI/CD activities should execute on GitHub-hosted runners wherever practical.
- WSL2 service availability across shutdown and restart remains subject to FV-009.
- Integrated resource capacity remains subject to FV-028.
- Authenticated external service operations remain subject to their respective feasibility assessments.

#### Architectural Impact

No architectural revisions are required based on the observed evidence.

Existing resource capacity and storage risks remain open pending integrated verification.

**Final disposition:** Conditionally feasible. Proceed with subsequent feasibility assessments.

### FV-002 — Application Licensing and Redistribution

Assessment date: December 20, 2026

Status: Conditionally Feasible

Chirpy was independently authored by the project owner
using instructional requirements and assistance from Boot.dev.

All nine identified Go modules use permissive primary
licenses (MIT or BSD-3-Clause).

Boot.dev will be acknowledged in the project documentation.
Applicable third-party notices will be preserved.

No licensing blocker has been identified. Remaining
distribution-specific obligations will be addressed
before publication of the application artifacts.

Architectural impact: None.
