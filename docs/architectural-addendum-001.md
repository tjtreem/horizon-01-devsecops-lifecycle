# Architectural Addendum 001

**Project:** Horizon 01 — DevSecOps Lifecycle\
**Date:** December 19, 2026\
**Origin:** Stage 1 Industry Alignment Review\
**Status:** Accepted

## 1. Purpose

This addendum establishes architectural refinements identified during the Horizon 01 industry alignment review.

The refinements strengthen repository governance, security boundaries, deployment reliability, artifact trust, operational measurement and architectural accountability.

These refinements supplement the original architectural decision records without fundamentally changing the approved technology stack or project scope.

## 2. Refinement Register

| ID | Architectural refinement | Status |
|---|---|---|
| AR-001 | Repository governance and release authorization | Accepted |
| AR-002 | Threat modeling and trusted execution boundaries | Accepted |
| AR-003 | Reconciliation reliability | Accepted |
| AR-004 | Deployment state and failure visibility | Accepted |
| AR-005 | Artifact trust verification | Accepted |
| AR-006 | Service reliability and recovery objectives | Accepted |
| AR-007 | Software delivery performance measurement | Accepted |
| AR-008 | Operational limitations and resource governance | Accepted |

## AR-001 — Repository Governance and Release Authorization

**Status:** Accepted

**Related decisions:** ADR-002, ADR-004, ADR-009, ADR-014, ADR-017, ADR-027.

**Industry guidance:** NIST SSDF, NIST SP 800-204D, OWASP SAMM and OpenGitOps principles.

### Finding

A public repository containing application source, deployment automation and authoritative desired state introduces distinct authorization and trust concerns.

Successful artifact creation must not independently grant unrestricted deployment authorization.

### Architectural Refinement

The repository and associated workflows shall implement controlled governance of application changes, artifact publishing and deployment authorization.

### Mandatory Requirements

- Protect authoritative repository branches against unauthorized modifications.
- Require applicable validation before changes become authoritative.
- Restrict workflow permissions according to least-privilege principles.
- Separate build, artifact publishing and production authorization capabilities where supported.
- Prevent untrusted contributions from accessing privileged credentials.
- Prevent public repository workflows from obtaining unrestricted local deployment execution access.
- Ensure production authorization remains explicit and traceable.
- Prevent automated desired-state updates from recursively initiating unnecessary application release workflows.

### Verification Expectations

Implementation shall demonstrate that:

- Unauthorized changes cannot become authoritative through normal repository procedures.
- Failed mandatory validation prevents release authorization.
- Untrusted workflow execution cannot access privileged deployment credentials.
- Production deployment cannot occur without applicable authorization.
- Desired-state updates do not create uncontrolled workflow execution cycles.

### Constraints

The project operates under individual ownership.

Repository governance shall acknowledge the limitations of single-operator approval and shall not claim independent organizational separation of duties.

Available repository protection and authorization mechanisms remain subject to feasibility verification.

## AR-002 — Threat Modeling and Trusted Execution Boundaries

**Status:** Accepted

**Related decisions:** ADR-009, ADR-010, ADR-016, ADR-017, ADR-019, ADR-024.

**Industry guidance:** NIST SSDF, NIST SP 800-204D and OWASP SAMM.

### Finding

Pull-based deployment reduces inbound exposure but does not independently establish the trustworthiness of retrieved content.

A compromised or unauthorized desired-state definition must not become an unrestricted local execution mechanism.

### Architectural Refinement

Establish a lightweight threat model and explicitly distinguish trusted executable automation from retrieved deployment data.

### Mandatory Requirements

- Identify critical system assets.
- Identify relevant trust boundaries.
- Identify credible threats and corresponding security controls.
- Establish trusted sources for executable deployment automation.
- Treat retrieved desired-state definitions as data requiring validation.
- Restrict desired-state parameters to explicitly supported deployment operations.
- Prevent retrieved data from providing unrestricted arbitrary command execution.
- Control updates to trusted executable automation independently of routine desired-state reconciliation.
- Reject unauthorized or malformed deployment instructions.

### Verification Expectations

Implementation shall demonstrate that:

- Invalid desired-state definitions are rejected safely.
- Unauthorized executable content is not executed.
- Retrieved data cannot bypass established deployment controls.
- Trusted automation updates follow a documented authorization process.
- Rejected deployment instructions do not unnecessarily disrupt healthy services.

### Constraints

Threat modeling shall remain proportionate to the project's architecture and operational environment.

A dedicated threat modeling platform is not required.

## AR-003 — Reconciliation Reliability

**Status:** Accepted

**Related decisions:** ADR-006, ADR-012, ADR-016, ADR-019, ADR-020, ADR-026.

**Industry guidance:** OpenGitOps principles and established reliability engineering practices.

### Finding

Periodic reconciliation introduces potential operational failures associated with concurrent execution, repeated operations and interrupted deployments.

Selecting an established automation tool does not independently guarantee idempotent or recoverable behavior.

### Architectural Refinement

Deployment reconciliation shall explicitly support idempotence, concurrency control and interruption recovery.

### Mandatory Requirements

- Repeated reconciliation of an already healthy and reconciled environment shall not cause unnecessary redeployment.
- Scheduled and manually initiated operations shall respect shared concurrency controls.
- Operational records shall persist independently of individual reconciliation executions.
- Interrupted operations shall inspect actual environment state before resuming or recovering.
- Incomplete operations shall not be incorrectly reported as successful.
- Recovery decisions shall account for the actual condition of the environment.
- Reconciliation behavior shall remain observable during normal and adverse conditions.

### Verification Expectations

Implementation shall demonstrate:

- Successful repeated reconciliation without unnecessary state changes.
- Safe handling of overlapping scheduled and manual execution attempts.
- Persistence of operational records following execution interruption.
- Correct evaluation of actual state following an interrupted deployment.
- Accurate reporting of incomplete, failed and recovered operations.

### Constraints

Concurrency and recovery mechanisms shall remain proportionate to single-host execution.

Distributed coordination infrastructure is not required.

## AR-004 — Deployment State and Failure Visibility

**Status:** Accepted

**Related decisions:** ADR-006, ADR-008, ADR-017, ADR-018, ADR-019.

**Industry guidance:** OpenGitOps principles and established reliability engineering practices.

### Finding

Successful rollback may restore application availability while leaving actual deployment state inconsistent with authoritative desired state.

Concealing this discrepancy would undermine operational accountability and declarative deployment integrity.

### Architectural Refinement

Maintain explicit deployment state representations and distinguish service health from reconciliation status and historical deployment outcomes.

### Mandatory State Representations

| State | Definition |
|---|---|
| Desired state | Authorized artifact digest and applicable configuration revision recorded in Git. |
| Actual state | Artifact and configuration currently operating within the environment. |
| Last known healthy state | Most recent artifact and configuration combination successfully validated. |
| Failed state | Artifact and configuration combination associated with a failed deployment. |

### Operational Status Model

| Status | Definition |
|---|---|
| Reconciled | Actual state matches authorized desired state and required validation succeeds. |
| Pending | An authorized deployment change awaits execution. |
| Deploying | Deployment or associated validation is in progress. |
| Degraded | Service operation or reconciliation is impaired, including unresolved desired-state discrepancies. |
| Failed | A deployment or recovery operation has failed and requires appropriate intervention. |

### Mandatory Requirements

- Preserve distinct desired, actual, last known healthy and failed-state records.
- Record the original deployment failure even when rollback succeeds.
- Report unresolved discrepancies between desired and actual state.
- Continue observing environment health while failed desired state remains suppressed.
- Prevent uncontrolled retries of failed artifact and configuration combinations.
- Resume deployment only following revised authorized desired state or an explicitly authorized retry.
- Preserve the authoritative Git history without automatically rewriting desired state to conceal failure.
- Generate actionable notifications for deployment failures and unresolved discrepancies.

### Verification Expectations

Implementation shall demonstrate:

- Accurate identification of desired and actual state.
- Successful rollback without false reporting of deployment success.
- Continued visibility of desired-state drift following rollback.
- Suppression of repeated unauthorized deployment attempts.
- Successful reconciliation following revised authorization or an explicitly authorized retry.

### Constraints

Operational status, service health and historical deployment outcomes may require separate representations.

A dedicated deployment state management platform is not required.

## AR-005 — Artifact Trust Verification

**Status:** Accepted

**Related decisions:** ADR-005, ADR-009, ADR-014, ADR-015, ADR-017, ADR-024.

**Industry guidance:** NIST SP 800-204D, NIST SSDF and SLSA.

### Finding

A cryptographically valid signature does not independently establish that an artifact originated from an authorized repository or trusted build process.

Artifact verification must establish identity, provenance and authorization.

### Architectural Refinement

Deployment eligibility shall require verification of artifact identity, trusted origin and correspondence with authoritative desired state.

### Mandatory Requirements

Verify the following before deployment:

- Expected immutable artifact digest.
- Authorized artifact repository.
- Trusted build workflow or build identity.
- Applicable cryptographic signature.
- Applicable build provenance.
- Correspondence between verified artifact identity and authorized desired state.

Verification failures shall prevent deployment without unnecessarily disrupting an existing healthy release.

### Verification Expectations

Implementation shall demonstrate rejection of:

- Unsigned artifacts.
- Artifacts with invalid signatures.
- Artifacts whose digests do not match authorized desired state.
- Artifacts associated with unauthorized repositories or build identities.
- Artifacts lacking required or valid provenance.

Implementation shall also demonstrate successful verification and deployment of an appropriately authorized artifact.

### Constraints

Signing, attestation and verification mechanisms remain subject to technology feasibility verification.

No formal SLSA level shall be claimed solely because individual supply chain controls have been implemented.

## AR-006 — Service Reliability and Recovery Objectives

**Status:** Accepted

**Related decisions:** ADR-006, ADR-008, ADR-011, ADR-021, ADR-025, ADR-026.

**Industry guidance:** Google Site Reliability Engineering practices and established recovery engineering principles.

### Finding

Operational dashboards and successful recovery demonstrations do not independently establish measurable service reliability.

Reliability and recovery claims require defined indicators, objectives and supporting evidence.

### Architectural Refinement

Establish measurable service reliability and recovery objectives appropriate to the project environment.

### Mandatory Measurements

| Measurement | Purpose |
|---|---|
| Availability SLI | Measure successful service operation over a defined observation period. |
| Latency SLI | Measure application response performance using a defined measurement method. |
| Availability SLO | Establish an explicit target for acceptable service availability. |
| Latency SLO | Establish an explicit target for acceptable response performance. |
| Recovery Point Objective | Establish acceptable data loss for applicable recovery scenarios. |
| Recovery Time Objective | Establish acceptable recovery duration for applicable failure scenarios. |

### Mandatory Requirements

- Define the measurement method for each applicable indicator.
- Establish numeric objectives using operational requirements and baseline measurements.
- Document measurement conditions and observation periods.
- Evaluate recovery objectives through controlled recovery exercises.
- Distinguish measured outcomes from target objectives.
- Document limitations associated with the simulated production environment.

### Verification Expectations

Implementation shall demonstrate:

- Collection of applicable availability and latency measurements.
- Evaluation of measured service behavior against documented objectives.
- Measurement of actual recovery duration.
- Evaluation of database recovery against applicable recovery point objectives.
- Evidence-based identification of reliability improvement opportunities.

### Constraints

Numeric objectives shall not be invented before relevant baseline measurements and operational requirements are established.

The project does not provide external customer service-level agreements.

## AR-007 — Software Delivery Performance Measurement

**Status:** Accepted

**Related decisions:** ADR-004, ADR-006, ADR-011, ADR-012, ADR-026, ADR-028.

**Industry guidance:** DORA software delivery performance practices.

### Finding

A functional delivery pipeline does not independently establish measurable software delivery performance.

The project requires operational records capable of supporting evidence-driven delivery evaluation.

### Architectural Refinement

Collect and evaluate the five applicable DORA software delivery performance metrics using actual project activity.

### Mandatory Measurements

| Metric | Intended evaluation |
|---|---|
| Deployment frequency | Frequency of successful deployments to the designated measurement environment. |
| Change lead time | Elapsed time from a defined committed change to successful deployment. |
| Change failure rate | Proportion of deployments requiring intervention because of deployment-related failure. |
| Failed deployment recovery time | Elapsed time required to recover from a failed deployment. |
| Deployment rework rate | Proportion of deployments representing unplanned work associated with production incidents or deployment-related problems. |

### Mandatory Requirements

- Define the measurement environment and observation period.
- Establish consistent event definitions and calculation methods.
- Record deployment and recovery events using actual operational evidence.
- Distinguish planned maintenance from applicable unplanned rework.
- Document missing observations and measurement limitations.
- Avoid unsupported organizational performance classifications.
- Use measurements to support continuous improvement.

### Verification Expectations

Implementation shall demonstrate:

- Collection of traceable deployment and recovery records.
- Calculation of applicable metrics from recorded events.
- Documentation of calculation methods and observation periods.
- Explicit identification of metrics that cannot yet be calculated meaningfully.
- Evidence-driven evaluation of software delivery performance.

### Constraints

The project has a limited number of deployments and a simulated production environment.

Measurements shall not be represented as statistically mature organizational performance benchmarks.

A dedicated analytics platform is not required.

Exact metric definitions and calculation boundaries shall be confirmed against applicable DORA guidance before finalizing measurement procedures.

## AR-008 — Operational Limitations and Resource Governance

**Status:** Accepted

**Related decisions:** ADR-003, ADR-007, ADR-013, ADR-020, ADR-021, ADR-022, ADR-025, ADR-028.

**Industry guidance:** Established reliability, security and operational engineering practices.

### Finding

The project deliberately operates within a constrained local execution environment.

Architectural claims must acknowledge shared failure domains, limited resources and individual operational ownership.

### Architectural Refinement

Explicitly document operational limitations and establish resource governance appropriate to the execution environment.

### Mandatory Limitations

| Limitation | Architectural implication |
|---|---|
| Single physical host | No independent host-level high availability. |
| Shared Docker infrastructure | Common runtime and infrastructure failure domain. |
| WSL2 execution | Deployment and scheduling depend on local environment availability. |
| Shared observability | Monitoring infrastructure remains vulnerable to shared host failure. |
| Limited hardware | Concurrent workloads require resource evaluation and control. |
| Local database backups | No guaranteed protection against complete device or storage loss. |
| Individual operator | Limited independent approval and separation of duties. |
| Simulated production | No external customer availability commitments. |

### Mandatory Requirements

- Establish host resource budgets through feasibility verification.
- Evaluate concurrent application and infrastructure resource consumption.
- Establish proportionate metrics and log retention policies.
- Evaluate database backup storage requirements.
- Establish operational execution schedules that account for resource limitations.
- Document shared dependencies and failure domains.
- Document security and reliability limitations.
- Avoid unsupported enterprise-scale operational claims.

### Verification Expectations

Implementation shall demonstrate:

- Measured resource consumption under representative operating conditions.
- Resource-conscious configuration of observability and supporting infrastructure.
- Documented retention and scheduling policies.
- Evaluation of applicable operational limitations.
- Transparent representation of demonstrated and undemonstrated capabilities.

### Constraints

Resource limitations shall not be addressed through unnecessary architectural expansion.

If feasibility verification identifies an unsatisfied requirement, the resulting architectural revision must be documented and justified.

## 3. Architectural Impact

The accepted refinements strengthen the following architectural domains:

| Domain | Refinements |
|---|---|
| Repository and release governance | AR-001 |
| Threat modeling and execution trust | AR-002 |
| Deployment reliability | AR-003, AR-004 |
| Software supply chain security | AR-005 |
| Service reliability and recovery | AR-006 |
| Engineering performance | AR-007 |
| Operational resource management | AR-008 |

No fundamental architectural redesign is required.

No additional technology platform is mandated by this addendum.

## 4. Implementation Governance

The requirements established by this addendum shall be incorporated into:

- Project requirements.
- Consolidated system architecture.
- Threat model.
- Technology feasibility verification.
- Implementation acceptance criteria.
- Risk register.
- Operational documentation.

Implementation shall remain consistent with both the original architectural decisions and these accepted refinements.

Where clarification is necessary, the accepted refinements govern the applicable architectural behavior.

Any subsequent deviation shall require documented technical justification.

## 5. Acceptance Status

All eight architectural refinements are accepted.

Implementation and operational verification remain pending.

Acceptance of this addendum establishes architectural intent and mandatory implementation expectations. It does not establish verified implementation compliance.

---

**Guiding principles:** Small scope. Complete lifecycle. Public deliverable. Genuine understanding. Industry alignment.
