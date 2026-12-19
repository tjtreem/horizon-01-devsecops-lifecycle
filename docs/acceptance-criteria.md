# Acceptance Criteria

**Project:** Horizon 01 — DevSecOps Lifecycle\
**Date:** December 19, 2026\
**Status:** Preliminary — subject to feasibility verification

## 1. Purpose

This document establishes the acceptance criteria governing implementation, verification and completion of Horizon 01.

Acceptance criteria translate approved requirements, architectural decisions, architectural refinements and security controls into observable engineering outcomes.

Project completion requires demonstrable evidence rather than assertions of functionality.

## 2. Acceptance Principles

- Every mandatory requirement shall have an identifiable verification method.
- Critical controls shall undergo positive and negative testing.
- Acceptance decisions shall be supported by reproducible evidence.
- Failed tests shall remain documented.
- Corrective actions shall undergo subsequent verification.
- Unverified capabilities shall not be represented as completed.
- Numeric performance and reliability objectives shall be established using relevant requirements and baseline measurements.
- Architectural limitations shall remain explicitly documented.
- Mandatory security controls shall not be bypassed to achieve project completion.

## 3. Acceptance Status Definitions

| Status | Definition |
|---|---|
| Pending | Verification has not commenced. |
| In progress | Verification activities are underway. |
| Passed | Recorded evidence satisfies the acceptance criterion. |
| Failed | Recorded evidence demonstrates that the criterion has not been satisfied. |
| Blocked | Verification cannot proceed because of an unresolved dependency or limitation. |
| Not applicable | An approved architectural revision establishes that the criterion no longer applies. |

A blocked or failed mandatory criterion prevents final project acceptance unless an authorized architectural revision resolves the underlying requirement.

## 4. Verification Methods

| Method | Description |
|---|---|
| Inspection | Examination of source code, configuration, documentation or operational records. |
| Automated test | Execution of reproducible automated validation. |
| Demonstration | Controlled execution of an operational capability. |
| Measurement | Collection and evaluation of quantitative operational evidence. |
| Negative test | Controlled verification that invalid or unauthorized behavior is rejected. |

Multiple verification methods may be applied to an individual acceptance criterion.

## 5. Application and Build Acceptance

**Related decisions:** ADR-001, ADR-005, ADR-012, ADR-013, ADR-026.

| ID | Acceptance criterion |
|---|---|
| AC-001 | Application source redistribution permissions and attribution requirements are established before public incorporation. |
| AC-002 | The application builds successfully using documented dependencies and build procedures. |
| AC-003 | Applicable application unit and integration tests execute successfully. |
| AC-004 | Application container images build reproducibly through the approved CI/CD workflow. |
| AC-005 | Application runtime configuration is supplied independently of the container image. |
| AC-006 | Missing or invalid mandatory configuration causes safe and observable failure. |
| AC-007 | Application health and representative functional interfaces support automated deployment validation. |
| AC-008 | Application instrumentation provides the required operational metrics and structured logs. |

**Required evidence:** Licensing assessment, build records, test results, container build results and controlled configuration validation.

## 6. Continuous Integration Acceptance

**Related decisions:** ADR-004, ADR-009, ADR-012, ADR-014, ADR-023, ADR-027.

| ID | Acceptance criterion |
|---|---|
| AC-009 | Applicable repository changes automatically initiate the appropriate integration workflow. |
| AC-010 | Application build and test failures prevent release eligibility. |
| AC-011 | Mandatory security validation participates in release eligibility. |
| AC-012 | Workflow permissions are restricted according to documented operational requirements. |
| AC-013 | Third-party GitHub Actions reference immutable commit hashes. |
| AC-014 | Untrusted contributions cannot access privileged workflow credentials through normal workflow execution. |
| AC-015 | Documentation-only and desired-state changes do not unnecessarily initiate application release workflows. |
| AC-016 | Automated desired-state updates do not create uncontrolled recursive workflow execution. |

**Required evidence:** Workflow definitions, successful and failed workflow executions, permission inspection and controlled trigger validation.

## 7. Security Validation Acceptance

**Related decisions:** ADR-009, ADR-010, ADR-023, ADR-024.

| ID | Acceptance criterion |
|---|---|
| AC-017 | Applicable static application security and code quality analysis executes successfully. |
| AC-018 | Go dependency vulnerability assessment executes through the approved validation process. |
| AC-019 | Container vulnerability assessment executes before release eligibility is established. |
| AC-020 | Critical vulnerability findings prevent release eligibility. |
| AC-021 | High-severity vulnerability findings prevent release eligibility unless an applicable documented risk acceptance exists. |
| AC-022 | Medium and low vulnerability findings are reported and tracked according to the approved security policy. |
| AC-023 | Mandatory secret detection identifies supported synthetic secret test fixtures. |
| AC-024 | Detected secrets prevent release eligibility independently of vulnerability severity. |
| AC-025 | Security validation results remain accessible and traceable to the evaluated release. |
| AC-026 | Periodic vulnerability reassessment is demonstrated. |

**Required evidence:** Security analysis results, controlled negative tests, gate enforcement results and applicable risk acceptance records.

Real credentials shall not be used in security test fixtures.

## 8. Artifact and Supply Chain Acceptance

**Related decisions:** ADR-005, ADR-015, ADR-024.

**Related refinement:** AR-005.

| ID | Acceptance criterion |
|---|---|
| AC-027 | Successfully validated application artifacts are published to the authorized container registry. |
| AC-028 | Published application artifacts are identified by immutable image digests. |
| AC-029 | A Software Bill of Materials is generated for each eligible application release. |
| AC-030 | Applicable build provenance is generated and associated with the release artifact. |
| AC-031 | Eligible release artifacts receive the required cryptographic signatures. |
| AC-032 | Local deployment verifies artifact digest, authorized repository, trusted build identity, signature and applicable provenance. |
| AC-033 | Unsigned or incorrectly signed artifacts are rejected. |
| AC-034 | Artifacts associated with unauthorized repositories or build identities are rejected. |
| AC-035 | Artifacts with missing or invalid required provenance are rejected. |
| AC-036 | Artifact verification failures do not unnecessarily disrupt an existing healthy release. |
| AC-037 | Staging and production promotion use the same validated application artifact digest. |

**Required evidence:** Registry records, artifact digests, SBOM artifacts, signature and provenance records, successful verification and controlled rejection tests.

## 9. Repository and Release Governance Acceptance

**Related decisions:** ADR-002, ADR-004, ADR-014, ADR-017, ADR-027.

**Related refinement:** AR-001.

| ID | Acceptance criterion |
|---|---|
| AC-038 | Authoritative repository branches implement applicable protection mechanisms. |
| AC-039 | Required validation prevents unauthorized or invalid changes from becoming authoritative through normal repository procedures. |
| AC-040 | Build, artifact publishing and production authorization permissions are appropriately restricted. |
| AC-041 | Successful release validation automatically authorizes applicable staging deployment. |
| AC-042 | Artifact publication alone does not authorize production deployment. |
| AC-043 | Production deployment requires explicit and traceable human authorization. |
| AC-044 | Authorized desired state identifies the applicable artifact digest and configuration revision. |
| AC-045 | Release authorization and deployment history remain independently traceable. |

**Required evidence:** Repository protection configuration, workflow permission inspection, authorization records and controlled unauthorized deployment tests.

Individual-operator limitations shall remain explicitly documented.

## 10. Deployment and Reconciliation Acceptance

**Related decisions:** ADR-016, ADR-017, ADR-018, ADR-019, ADR-020.

**Related refinements:** AR-002, AR-003, AR-004.

| ID | Acceptance criterion |
|---|---|
| AC-046 | Local deployment reconciliation retrieves authoritative desired state through outbound connections. |
| AC-047 | Public repository workflows do not receive unrestricted local deployment execution access. |
| AC-048 | Retrieved desired-state definitions undergo validation before operational changes occur. |
| AC-049 | Malformed or unsupported desired-state definitions are rejected safely. |
| AC-050 | Retrieved desired-state data cannot introduce unrestricted arbitrary command execution. |
| AC-051 | Trusted executable automation remains independently controlled. |
| AC-052 | Scheduled reconciliation executes through the approved systemd mechanism. |
| AC-053 | Authorized manual reconciliation uses the same applicable operational controls. |
| AC-054 | Concurrent reconciliation attempts cannot perform conflicting environment modifications. |
| AC-055 | Reconciliation of an already healthy and reconciled environment causes no unnecessary redeployment. |
| AC-056 | Deployment state records persist independently of individual execution processes. |
| AC-057 | Interrupted deployment recovery evaluates actual environment state before proceeding. |
| AC-058 | Incomplete deployment operations are not incorrectly reported as successful. |
| AC-059 | Successful deployment validates infrastructure, application health and representative functionality. |
| AC-060 | Actual deployment state can be compared with authoritative desired state. |

**Required evidence:** Automation definitions, service and timer records, controlled reconciliation demonstrations, idempotence results, concurrency tests and interruption recovery results.

## 11. Environment Isolation and Configuration Acceptance

**Related decisions:** ADR-007, ADR-009, ADR-010, ADR-013, ADR-025.

| ID | Acceptance criterion |
|---|---|
| AC-061 | Staging and production operate through distinct application containers. |
| AC-062 | Environment-specific networks provide the intended logical isolation. |
| AC-063 | Staging and production use independent database instances and persistent storage. |
| AC-064 | Environment-specific credentials remain independent. |
| AC-065 | Non-secret configuration is version-controlled and traceable. |
| AC-066 | Secrets are excluded from public repository content and application artifacts. |
| AC-067 | Operational logging does not disclose credentials or other prohibited sensitive information. |
| AC-068 | Application containers execute without root privileges where required by the approved architecture. |
| AC-069 | Access to privileged Docker management capabilities is appropriately restricted. |
| AC-070 | Unauthorized cross-environment access is rejected by applicable isolation controls. |

**Required evidence:** Compose configuration, runtime inspection, credential management documentation and controlled isolation tests.

Logical isolation shall not be represented as independent host-level security isolation.

## 12. Deployment Failure and Recovery Acceptance

**Related decisions:** ADR-006, ADR-018, ADR-025.

**Related refinements:** AR-003, AR-004.

| ID | Acceptance criterion |
|---|---|
| AC-071 | Successful deployment establishes a verified last known healthy release. |
| AC-072 | Failed post-deployment validation automatically initiates applicable rollback procedures. |
| AC-073 | Rollback restores the last known healthy application artifact and applicable configuration. |
| AC-074 | Restored application operation undergoes independent post-recovery validation. |
| AC-075 | The original deployment remains recorded as failed after successful rollback. |
| AC-076 | Deployment failure and recovery diagnostic evidence is preserved. |
| AC-077 | Desired-state discrepancies remain observable after rollback. |
| AC-078 | Failed artifact and configuration combinations remain suppressed during subsequent reconciliation. |
| AC-079 | Environment health continues to be observed while failed desired state remains suppressed. |
| AC-080 | Revised authorized desired state or explicit authorized retry permits subsequent deployment. |
| AC-081 | Deployment automation does not automatically rewrite authoritative Git desired state to conceal failure. |
| AC-082 | Failed rollback produces an actionable failure outcome requiring appropriate intervention. |
| AC-083 | Initial deployment failure terminates safely when no last known healthy release exists. |

**Required evidence:** Controlled successful deployment, failed deployment, successful rollback, failed rollback, initial deployment failure and subsequent reconciliation records.

Recovery shall not be represented as zero-downtime operation unless independently demonstrated.

## 13. Database Lifecycle Acceptance

**Related decisions:** ADR-006, ADR-011, ADR-025.

**Related refinement:** AR-006.

| ID | Acceptance criterion |
|---|---|
| AC-084 | Database schema migrations execute through the approved migration mechanism. |
| AC-085 | Demonstrated schema changes preserve compatibility with the applicable rollback release. |
| AC-086 | Database backups are generated through the approved backup procedure. |
| AC-087 | Backup artifacts are stored outside active database volumes. |
| AC-088 | Backup scheduling operates through the approved automation mechanism. |
| AC-089 | A database backup is successfully restored into an appropriate isolated recovery environment. |
| AC-090 | Restored data is validated against documented recovery expectations. |
| AC-091 | Database restoration requires explicit authorization. |
| AC-092 | Application rollback does not automatically initiate database restoration. |
| AC-093 | Actual database recovery duration and recovered data state are measured. |
| AC-094 | Backup retention and storage requirements are documented and verified. |

**Required evidence:** Migration records, backup artifacts, restoration results, data validation and recovery measurements.

Local backup capability shall not be represented as protection against complete host or storage-device loss.

## 14. Observability Acceptance

**Related decisions:** ADR-008, ADR-021, ADR-022.

**Related refinements:** AR-004, AR-006, AR-008.

| ID | Acceptance criterion |
|---|---|
| AC-095 | Application request volume is collected and observable. |
| AC-096 | Application error rates are collected and observable. |
| AC-097 | Application request latency is collected and observable. |
| AC-098 | Container CPU utilization is collected and observable. |
| AC-099 | Container memory utilization is collected and observable. |
| AC-100 | Telemetry distinguishes staging and production environments. |
| AC-101 | Grafana dashboards display applicable application and infrastructure measurements. |
| AC-102 | Controlled application unavailability produces the expected alert. |
| AC-103 | Controlled application error conditions produce the expected alert. |
| AC-104 | Alert routing and resolution behavior are demonstrated. |
| AC-105 | Application logs are structured and accessible through the approved logging mechanism. |
| AC-106 | Deployment automation diagnostics are accessible through journald and applicable persistent records. |
| AC-107 | Operational interfaces implement appropriate access restrictions. |
| AC-108 | Application deployments do not unnecessarily restart shared observability infrastructure. |
| AC-109 | Metrics and logging retention policies are configured and documented. |

**Required evidence:** Metrics queries, dashboard captures, controlled alert results, structured logs, operational diagnostics and configuration inspection.

## 15. Reliability and Performance Acceptance

**Related decisions:** ADR-008, ADR-011, ADR-025, ADR-026.

**Related refinement:** AR-006.

| ID | Acceptance criterion |
|---|---|
| AC-110 | An availability Service Level Indicator is defined and measured. |
| AC-111 | A latency Service Level Indicator is defined and measured. |
| AC-112 | Numeric availability and latency Service Level Objectives are established using documented requirements and baseline evidence. |
| AC-113 | Applicable measured service behavior is evaluated against established objectives. |
| AC-114 | A Recovery Point Objective is established for applicable database recovery scenarios. |
| AC-115 | A Recovery Time Objective is established for applicable recovery scenarios. |
| AC-116 | Actual recovery outcomes are evaluated against documented recovery objectives. |
| AC-117 | A controlled k6 workload produces reproducible application performance measurements. |
| AC-118 | Performance testing remains within established safe host resource limits. |

**Required evidence:** SLI definitions, baseline measurements, SLO definitions, recovery objectives, performance test results and recovery exercise records.

### 15.1 Preliminary Objective Register

| Objective | Target | Status |
|---|---|---|
| Availability SLO | Pending | Not established |
| Latency SLO | Pending | Not established |
| Application recovery time | Pending | Not established |
| Database recovery time | Pending | Not established |
| Database recovery point | Pending | Not established |
| Representative workload | Pending | Not established |
| Observation period | Pending | Not established |

Numeric objectives shall be established after relevant baseline measurements and operational requirements are available.

## 16. Operational Maintenance and Improvement Acceptance

**Related decisions:** ADR-011, ADR-012, ADR-028.

**Related refinement:** AR-007.

| ID | Acceptance criterion |
|---|---|
| AC-119 | At least one dependency or container base-image maintenance cycle is completed. |
| AC-120 | Maintenance changes undergo applicable build, test, security and deployment validation. |
| AC-121 | At least one controlled operational incident is detected, investigated and resolved. |
| AC-122 | Incident documentation identifies observed symptoms, contributing factors, recovery actions and lessons learned. |
| AC-123 | At least one engineering improvement is implemented using operational evidence. |
| AC-124 | Improvement outcomes are evaluated against relevant baseline evidence. |
| AC-125 | Deployment frequency is calculated from applicable operational records where sufficient observations exist. |
| AC-126 | Change lead time is calculated from applicable operational records where sufficient observations exist. |
| AC-127 | Change failure rate is calculated from applicable operational records where sufficient observations exist. |
| AC-128 | Failed deployment recovery time is calculated from applicable operational records where sufficient observations exist. |
| AC-129 | Deployment rework rate is calculated from applicable operational records where sufficient observations exist. |
| AC-130 | Delivery measurement definitions, calculation methods, observation periods and limitations are documented. |

**Required evidence:** Maintenance records, incident report, improvement records, baseline comparisons and software delivery measurements.

Metrics that cannot be meaningfully calculated shall be explicitly identified and justified rather than assigned fabricated values.

## 17. Resource Governance Acceptance

**Related decisions:** ADR-003, ADR-007, ADR-021, ADR-022, ADR-028.

**Related refinement:** AR-008.

| ID | Acceptance criterion |
|---|---|
| AC-131 | Local host and WSL2 resource baselines are documented. |
| AC-132 | Combined staging, production and observability resource consumption is measured. |
| AC-133 | Operational memory, CPU and storage budgets are established using feasibility evidence. |
| AC-134 | Representative concurrent workloads operate within established resource budgets. |
| AC-135 | Backup, reconciliation and performance testing schedules account for resource limitations. |
| AC-136 | Shared infrastructure dependencies and failure domains are documented. |
| AC-137 | WSL2 availability and scheduling limitations are documented and evaluated. |
| AC-138 | Applicable technology usage and financial limitations are documented. |

**Required evidence:** Resource measurements, operating budgets, retention configuration, scheduling assessment and technology capability records.

## 18. Documentation and Reproducibility Acceptance

**Related decisions:** ADR-002, ADR-011, ADR-012, ADR-027, ADR-028.

| ID | Acceptance criterion |
|---|---|
| AC-139 | The public repository contains an accurate project overview and navigation structure. |
| AC-140 | Project requirements and architectural decisions are documented. |
| AC-141 | Industry alignment findings and architectural refinements are documented. |
| AC-142 | The threat model and risk register reflect the implemented architecture. |
| AC-143 | Technology feasibility findings are supported by documented evidence. |
| AC-144 | Installation, configuration and operational procedures are reproducible. |
| AC-145 | Deployment, rollback, troubleshooting and database recovery runbooks are available. |
| AC-146 | Acceptance test results are traceable to applicable criteria. |
| AC-147 | Architectural revisions and implementation changes remain traceable through Git history. |
| AC-148 | Public documentation distinguishes implemented, verified, deferred and unsupported capabilities. |
| AC-149 | Published project evidence excludes credentials and prohibited sensitive information. |
| AC-150 | Applicable application attribution and licensing requirements are satisfied. |

**Required evidence:** Repository inspection, documentation review, Git history and reproducibility demonstrations.

## 19. Verification Evidence Record

Each acceptance verification shall document the following information.

| Field | Description |
|---|---|
| Criterion ID | Corresponding acceptance criterion |
| Requirement references | Applicable requirements, decisions, refinements or security controls |
| Verification date | Date of verification |
| Verification method | Inspection, automated test, demonstration, measurement or negative test |
| Preconditions | Required environment and initial state |
| Expected outcome | Defined successful behavior |
| Observed outcome | Actual behavior |
| Evidence reference | Relevant test output, logs, measurements or repository artifacts |
| Status | Resulting acceptance status |
| Corrective action | Required remediation where applicable |
| Retest reference | Subsequent verification evidence where applicable |

Evidence may satisfy multiple acceptance criteria when the relationship is explicitly documented.

Sensitive information shall be removed from publicly accessible evidence.

## 20. Requirements Traceability

Final acceptance criteria shall be mapped to the applicable:

- Functional requirements.
- Non-functional requirements.
- Technology verification requirements.
- Engineering measurement requirements.
- Documentation requirements.
- Architectural decision records.
- Architectural refinements.
- Threat model security controls.

The preliminary criteria in this document establish domain-level coverage.

Detailed requirement-to-criterion traceability shall be finalized following feasibility verification.

## 21. Stage 1 Exit Criteria

Stage 1 shall be considered complete when:

- Project requirements are documented.
- Architectural decisions are accepted.
- Industry alignment review is completed.
- Architectural refinements are incorporated.
- Threat modeling is completed at the appropriate architectural level.
- Mandatory technology feasibility assessments have documented dispositions.
- Significant architectural risks have documented treatment decisions.
- Necessary architectural revisions are accepted.
- Implementation acceptance criteria are finalized.
- Implementation-dependent numeric objectives are identified with documented measurement procedures.
- Stage 1 documentation is preserved through a verified Git checkpoint.

Stage 1 completion authorizes progression into implementation.

It does not establish that operational capabilities have been implemented.

## 22. Stage 2 Exit Criteria

Stage 2 shall be considered complete when:

- The approved architecture has been implemented.
- Mandatory acceptance criteria have been satisfied.
- Critical security and recovery controls have undergone positive and negative testing.
- Operational maintenance and incident recovery have been demonstrated.
- Database backup and restoration have been verified.
- Applicable operational measurements have been collected and evaluated.
- An evidence-driven engineering improvement has been demonstrated.
- Required operational documentation is complete.
- Remaining limitations and residual risks are documented.
- Final implementation evidence is preserved through verified Git checkpoints.

## 23. Final Project Acceptance

Horizon 01 shall be accepted as complete when both engineering stages have satisfied their applicable exit criteria.

The completed public repository shall provide sufficient evidence to demonstrate the implemented DevSecOps lifecycle and its operational characteristics.

Project acceptance shall not imply:

- Formal security certification.
- Verified compliance with every referenced industry framework.
- Enterprise-scale operational maturity.
- Independent host-level high availability.
- External customer service-level commitments.
- Complete elimination of security or operational risk.

## 24. Current Acceptance Summary

| Status | Count |
|---|---|
| Pending | 150 |
| In progress | 0 |
| Passed | 0 |
| Failed | 0 |
| Blocked | 0 |
| Not applicable | 0 |

**Overall acceptance status:** Pending.

The acceptance criteria remain preliminary until technology feasibility verification is completed.

---

**Guiding principles:** Small scope. Complete lifecycle. Public deliverable. Genuine understanding. Industry alignment.
