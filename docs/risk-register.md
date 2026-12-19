# Risk Register

**Project:** Horizon 01 — DevSecOps Lifecycle\
**Date:** December 19, 2026\
**Status:** Preliminary — subject to feasibility verification

## 1. Purpose

This document identifies and tracks technical, security, operational, financial and project delivery risks associated with Horizon 01.

Risk management supports informed engineering decisions, architectural proportionality and successful project completion.

The risk register complements the threat model without duplicating its detailed security threat assessment.

## 2. Risk Management Principles

- Identify risks before they become operational problems.
- Prioritize risks according to likelihood and potential impact.
- Establish proportionate mitigation strategies.
- Assign responsibility for risk treatment.
- Evaluate residual risk following mitigation.
- Document accepted limitations.
- Reassess risks when architectural or operational conditions change.
- Avoid introducing unnecessary complexity solely to eliminate low-priority risks.

## 3. Risk Assessment Methodology

### 3.1 Likelihood

| Rating | Score | Definition |
|---|---|---|
| Low | 1 | Unlikely under anticipated project conditions. |
| Moderate | 2 | Reasonably possible under anticipated project conditions. |
| High | 3 | Likely to occur without appropriate intervention. |

### 3.2 Impact

| Rating | Score | Definition |
|---|---|---|
| Low | 1 | Limited disruption requiring minor corrective action. |
| Moderate | 2 | Meaningful disruption, rework or degradation of project capabilities. |
| High | 3 | Significant security compromise, data loss, architectural failure or inability to complete mandatory project objectives. |

### 3.3 Risk Scoring

Risk score is calculated by multiplying likelihood by impact.

| Score | Priority |
|---|---|
| 1–2 | Low |
| 3–4 | Moderate |
| 6 | High |
| 9 | Critical |

Risk scores represent preliminary engineering judgments rather than statistically established probabilities.

Risk priority classifications are independent of vulnerability severity classifications established by the security acceptance policy.

### 3.4 Risk Treatment

| Treatment | Description |
|---|---|
| Mitigate | Reduce likelihood or impact through appropriate controls. |
| Avoid | Eliminate the activity or condition introducing the risk. |
| Accept | Acknowledge and retain the risk with documented justification. |
| Transfer | Assign applicable responsibility through an appropriate external arrangement. |

### 3.5 Risk Status

| Status | Definition |
|---|---|
| Open | Risk has been identified and requires evaluation or treatment. |
| Mitigation in progress | Applicable risk treatment activities are underway. |
| Mitigated | Implemented controls have reduced the risk and supporting evidence exists. |
| Accepted | Residual risk has been explicitly accepted with documented justification. |
| Closed | The underlying risk is no longer applicable. |

Proposed mitigation does not establish that a risk has been mitigated.

## 4. Risk Summary Register

| ID | Risk | Likelihood | Impact | Score | Priority |
|---|---|---|---|---|---|
| RK-001 | Insufficient local memory or processing capacity | High | High | 9 | Critical |
| RK-002 | Insufficient storage capacity | Moderate | High | 6 | High |
| RK-003 | WSL2 scheduling and availability limitations | High | Moderate | 6 | High |
| RK-004 | Application licensing or redistribution restrictions | Moderate | High | 6 | High |
| RK-005 | Technology incompatibility | Moderate | High | 6 | High |
| RK-006 | External service usage or financial limitations | Moderate | High | 6 | High |
| RK-007 | Repository or operator identity compromise | Moderate | High | 6 | High |
| RK-008 | Workflow credential or secret exposure | Moderate | High | 6 | High |
| RK-009 | Software supply chain compromise | Moderate | High | 6 | High |
| RK-010 | Unauthorized local execution or privileged Docker access | Moderate | High | 6 | High |
| RK-011 | Deployment reconciliation or rollback failure | Moderate | High | 6 | High |
| RK-012 | Database migration incompatibility or data loss | Moderate | High | 6 | High |
| RK-013 | Complete host or storage-device failure | Moderate | High | 6 | High |
| RK-014 | External service interruption | Moderate | Moderate | 4 | Moderate |
| RK-015 | Shared observability failure | Moderate | Moderate | 4 | Moderate |
| RK-016 | Inadequate operational measurement evidence | Moderate | Moderate | 4 | Moderate |
| RK-017 | Excessive architectural or testing scope | High | High | 9 | Critical |
| RK-018 | Insufficient independent separation of duties | High | Moderate | 6 | High |
| RK-019 | Documentation and implementation divergence | Moderate | Moderate | 4 | Moderate |
| RK-020 | Interruption of project development | Moderate | High | 6 | High |

All risks are initially open.

Risk ratings shall be reassessed following feasibility verification and implementation of applicable controls.

## 5. Detailed Risk Assessments

### RK-001 — Insufficient Local Memory or Processing Capacity

**Category:** Technical and operational\
**Priority:** Critical\
**Proposed treatment:** Mitigate

**Description:** Concurrent staging, production, database and observability workloads may exceed available local computing resources.

**Potential consequences:**

- Application instability.
- Host performance degradation.
- Inability to operate the complete proposed architecture.
- Unreliable performance measurements.

**Proposed mitigation:**

- Establish host and WSL2 resource baselines.
- Measure individual and combined workload consumption.
- Configure proportionate resource limits.
- Restrict metrics and logging retention.
- Schedule resource-intensive operations appropriately.
- Evaluate architectural simplification if mandatory workloads cannot operate reliably.

**Verification references:** FV-001, FV-028, AR-008.

### RK-002 — Insufficient Storage Capacity

**Category:** Technical and operational\
**Priority:** High\
**Proposed treatment:** Mitigate

**Description:** Container images, database volumes, backups, metrics and logs may consume available storage.

**Proposed mitigation:**

- Establish available storage capacity.
- Configure appropriate retention and rotation policies.
- Monitor storage consumption.
- Establish controlled cleanup procedures.
- Preserve required operational and recovery evidence.

**Verification references:** FV-001, FV-013, FV-025, FV-028.

### RK-003 — WSL2 Scheduling and Availability Limitations

**Category:** Operational\
**Priority:** High\
**Proposed treatment:** Mitigate and evaluate residual risk

**Description:** Local deployment reconciliation and scheduled maintenance depend on WSL2 availability and host operating conditions.

**Proposed mitigation:**

- Verify systemd service and timer behavior.
- Evaluate host shutdown and restart behavior.
- Support authorized manual reconciliation.
- Inspect actual deployment state following interruption.
- Document scheduling and availability limitations.

**Verification references:** FV-009, FV-010, AR-003, AR-008.

### RK-004 — Application Licensing or Redistribution Restrictions

**Category:** Legal and project delivery\
**Priority:** High\
**Proposed treatment:** Mitigate or avoid

**Description:** Existing instructional application source may have redistribution restrictions affecting public repository publication.

**Proposed mitigation:**

- Identify applicable source licensing and instructional material terms.
- Establish attribution requirements.
- Exclude source code until redistribution permissions are established.
- Evaluate an appropriately licensed alternative workload if necessary.

**Verification reference:** FV-002.

### RK-005 — Technology Incompatibility

**Category:** Technical\
**Priority:** High\
**Proposed treatment:** Mitigate

**Description:** Selected technologies may not satisfy required capabilities within the local execution environment or approved architecture.

**Proposed mitigation:**

- Conduct focused feasibility verification.
- Confirm supported versions and integration mechanisms.
- Prioritize critical dependency verification.
- Document incompatible capabilities.
- Introduce alternative technologies only through approved architectural revision.

**Verification references:** Applicable technology feasibility assessments.

### RK-006 — External Service Usage or Financial Limitations

**Category:** Financial and technical\
**Priority:** High\
**Proposed treatment:** Mitigate or avoid

**Description:** External service restrictions, usage quotas or subscription requirements may prevent implementation of mandatory capabilities.

**Proposed mitigation:**

- Verify applicable public repository and free-tier entitlements.
- Identify usage, storage and execution limits.
- Avoid unnecessary paid infrastructure.
- Evaluate established alternatives when mandatory capabilities are unavailable.
- Obtain explicit authorization before introducing financial commitments.

**Verification references:** FV-004, FV-005, FV-007, FV-014, FV-015, FV-016, FV-019.

### RK-007 — Repository or Operator Identity Compromise

**Category:** Security\
**Priority:** High\
**Proposed treatment:** Mitigate

**Description:** Compromise of an authorized identity may permit unauthorized repository changes, workflow modifications or release authorization.

**Proposed mitigation:**

- Apply appropriate authentication protections.
- Restrict repository and workflow privileges.
- Protect authoritative repository branches.
- Maintain traceable change and authorization records.
- Document individual-operator limitations.

**Threat model references:** TH-001, TH-002, TH-004, TH-005.

### RK-008 — Workflow Credential or Secret Exposure

**Category:** Security\
**Priority:** High\
**Proposed treatment:** Mitigate

**Description:** Credentials may be exposed through source control, workflow execution, application artifacts or operational logs.

**Proposed mitigation:**

- Implement mandatory secret detection.
- Externalize credentials.
- Restrict workflow permissions.
- Prevent untrusted contributions from accessing privileged credentials.
- Validate logging and artifact content.
- Document credential revocation and replacement procedures.

**Threat model references:** TH-003, TH-019.

### RK-009 — Software Supply Chain Compromise

**Category:** Security\
**Priority:** High\
**Proposed treatment:** Mitigate

**Description:** Compromised dependencies, workflow components or release artifacts may introduce unauthorized executable software.

**Proposed mitigation:**

- Assess application dependencies and container vulnerabilities.
- Pin third-party GitHub Actions to immutable commit hashes.
- Generate Software Bills of Materials.
- Generate applicable build provenance.
- Sign release artifacts.
- Verify artifact identity, provenance and trusted origin before deployment.

**Threat model references:** TH-006 through TH-011.

### RK-010 — Unauthorized Local Execution or Privileged Docker Access

**Category:** Security\
**Priority:** High\
**Proposed treatment:** Mitigate

**Description:** Untrusted deployment data or unauthorized access to privileged Docker capabilities may compromise the local execution environment.

**Proposed mitigation:**

- Separate trusted executable automation from retrieved deployment data.
- Validate desired-state definitions.
- Restrict supported deployment parameters.
- Restrict privileged infrastructure access.
- Reject unauthorized execution.
- Verify relevant container security controls.

**Threat model references:** TH-012 through TH-015, TH-033.

### RK-011 — Deployment Reconciliation or Rollback Failure

**Category:** Reliability and operational\
**Priority:** High\
**Proposed treatment:** Mitigate

**Description:** Interrupted, concurrent or unsuccessful deployment operations may leave the environment in an inconsistent or unavailable state.

**Proposed mitigation:**

- Implement idempotent deployment automation.
- Establish concurrency controls.
- Preserve persistent deployment state records.
- Validate post-deployment operation.
- Maintain last known healthy release information.
- Verify rollback and interruption recovery.
- Suppress repeated deployment of known failed releases.

**Threat model references:** TH-016, TH-017, TH-018.

### RK-012 — Database Migration Incompatibility or Data Loss

**Category:** Reliability and data integrity\
**Priority:** High\
**Proposed treatment:** Mitigate

**Description:** Incompatible schema changes, failed recovery operations or unauthorized database modifications may cause application failure or persistent data loss.

**Proposed mitigation:**

- Use controlled database migrations.
- Maintain applicable rollback compatibility.
- Establish scheduled backups.
- Store backups outside active database volumes.
- Verify actual restoration.
- Require explicit database restoration authorization.
- Measure recovery outcomes.

**Threat model references:** TH-024, TH-025, TH-029, TH-030.

### RK-013 — Complete Host or Storage-Device Failure

**Category:** Infrastructure and disaster recovery\
**Priority:** High\
**Proposed treatment:** Mitigate and evaluate residual risk

**Description:** Failure of the physical host or storage device may simultaneously affect application environments, observability infrastructure and local recovery resources.

**Proposed mitigation:**

- Preserve source code and non-secret configuration through verified remote Git checkpoints.
- Maintain reproducible infrastructure definitions.
- Document database backup limitations.
- Establish recovery procedures appropriate to available resources.
- Explicitly document the absence of independent host-level resilience.

**Residual limitation:** Remote Git repositories preserve committed project content but do not independently protect local database data or uncommitted operational state.

**Threat model reference:** TH-031.

### RK-014 — External Service Interruption

**Category:** Operational dependency\
**Priority:** Moderate\
**Proposed treatment:** Mitigate

**Description:** GitHub, Docker Hub or other external service interruptions may prevent integration, artifact retrieval or deployment reconciliation.

**Proposed mitigation:**

- Preserve healthy existing deployments where possible.
- Handle retrieval failures safely.
- Record actionable diagnostics.
- Resume authorized operations when dependencies become available.
- Document external service dependencies.

**Threat model reference:** TH-032.

### RK-015 — Shared Observability Failure

**Category:** Operational\
**Priority:** Moderate\
**Proposed treatment:** Mitigate and evaluate residual risk

**Description:** Failure of shared observability infrastructure may reduce visibility into both application environments.

**Proposed mitigation:**

- Operate observability independently of application deployment lifecycles.
- Retain native application and automation diagnostics.
- Monitor applicable observability component health.
- Document shared infrastructure failure domains.

**Verification references:** FV-021 through FV-025, AR-008.

### RK-016 — Inadequate Operational Measurement Evidence

**Category:** Engineering measurement\
**Priority:** Moderate\
**Proposed treatment:** Mitigate

**Description:** Limited operational activity or inconsistent measurement definitions may prevent meaningful reliability and software delivery performance evaluation.

**Proposed mitigation:**

- Establish consistent measurement definitions.
- Record actual deployment and recovery events.
- Conduct controlled operational exercises.
- Document observation periods and sample sizes.
- Identify measurements that cannot be calculated meaningfully.
- Avoid unsupported performance claims.

**Verification references:** AR-006, AR-007.

### RK-017 — Excessive Architectural or Testing Scope

**Category:** Project delivery\
**Priority:** Critical\
**Proposed treatment:** Mitigate

**Description:** Excessive architectural deliberation, documentation, technology adoption or testing complexity may delay project completion and undermine the immediate professional development objective.

**Proposed mitigation:**

- Maintain the approved architectural scope.
- Prefer established technologies and reusable automation.
- Consolidate related feasibility assessments.
- Consolidate acceptance criteria into meaningful verification scenarios.
- Avoid redundant tests and documentation.
- Defer optional enhancements to subsequent projects.
- Require documented justification for architectural expansion.
- Prioritize functional completion and publicly demonstrable engineering outcomes.

**Verification references:** ADR-028 and Stage 1 completion criteria.

### RK-018 — Insufficient Independent Separation of Duties

**Category:** Security governance\
**Priority:** High\
**Proposed treatment:** Mitigate and evaluate residual risk

**Description:** Individual project ownership limits independent review, release authorization and operational oversight.

**Proposed mitigation:**

- Implement applicable repository protection mechanisms.
- Separate workflow permissions and operational responsibilities where practical.
- Maintain explicit production authorization.
- Preserve traceable decision and release records.
- Document limitations of individual-operator governance.

**Verification references:** FV-004, AR-001, AR-008.

### RK-019 — Documentation and Implementation Divergence

**Category:** Maintainability\
**Priority:** Moderate\
**Proposed treatment:** Mitigate

**Description:** Architectural documentation may become inaccurate as implementation decisions and technology capabilities evolve.

**Proposed mitigation:**

- Maintain documentation within the project repository.
- Update affected documentation alongside significant changes.
- Preserve architectural revision history.
- Review documentation at mandatory Git checkpoints.
- Distinguish proposed capabilities from verified capabilities.

**Verification references:** ADR-027, ADR-028.

### RK-020 — Interruption of Project Development

**Category:** Project delivery\
**Priority:** High\
**Proposed treatment:** Mitigate

**Description:** Equipment limitations, changing availability or external commitments may interrupt development and cause loss of engineering continuity.

**Proposed mitigation:**

- Maintain mandatory Git checkpoints.
- Push verified checkpoints to the remote repository.
- Document completed work and outstanding activities.
- Organize work into independently meaningful milestones.
- Preserve reproducible implementation and verification procedures.
- Avoid unnecessary dependence on uninterrupted development sessions.

**Verification references:** Project engineering governance and Stage 1 completion criteria.

## 6. Risk Ownership

The project owner is responsible for:

- Reviewing identified risks.
- Approving architectural risk treatment decisions.
- Evaluating mitigation evidence.
- Authorizing applicable residual risk acceptance.
- Maintaining the risk register.

Automated security validation and operational monitoring support risk management but do not replace engineering judgment.

## 7. Residual Risk Acceptance

Residual risk acceptance shall document:

- Risk identifier.
- Implemented mitigation measures.
- Supporting verification evidence.
- Remaining likelihood and impact.
- Reason for accepting the residual risk.
- Applicable review conditions.
- Acceptance date and authorization.

Risk acceptance shall not be used to bypass mandatory security controls or conceal unsatisfied acceptance criteria.

Critical vulnerability findings remain subject to the approved security acceptance policy.

## 8. Risk Review Schedule

The risk register shall be reviewed:

- Following technology feasibility verification.
- Before Stage 1 completion.
- Following significant architectural revisions.
- Following material security findings.
- Following significant operational incidents.
- Before final project acceptance.

Additional review shall occur when emerging conditions materially affect project feasibility or delivery.

## 9. Preliminary Risk Summary

| Priority | Count |
|---|---|
| Critical | 2 |
| High | 14 |
| Moderate | 4 |
| Low | 0 |
| Total | 20 |

| Status | Count |
|---|---|
| Open | 20 |
| Mitigation in progress | 0 |
| Mitigated | 0 |
| Accepted | 0 |
| Closed | 0 |

The two highest-priority preliminary risks are local computing capacity and excessive project scope.

Both require active engineering attention throughout the project.

No risk is represented as mitigated solely because a proposed control has been documented.

---

**Guiding principles:** Small scope. Complete lifecycle. Public deliverable. Genuine understanding. Industry alignment.
