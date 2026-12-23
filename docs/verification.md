# Horizon 01 — Engineering Verification

## 1. Purpose

This document records technology feasibility findings, implementation verification and operational test results.

Verification focuses on demonstrating working capabilities, identifying limitations and resolving genuine engineering blockers.

## 2. Feasibility Findings

### Host and Execution Environment

**Assessment date:** December 20, 2026

**Status:** Conditionally Feasible

| Component | Verified Environment |
|---|---|
| Host processor | AMD Ryzen 5 5500U, 6 cores, 12 logical processors |
| Host memory | 5.84 GiB usable |
| Linux environment | Ubuntu 24.04.2 LTS, WSL2 |
| WSL memory | 2.8 GiB |
| Docker Engine | 29.10.2 |
| Docker Compose | 5.8.1 |
| Docker Desktop | 4.103.0 |
| systemd | 255.4 |

Docker and Compose are available. systemd is active, with an unrelated failed Postfix service.

Outbound HTTPS connectivity to GitHub and the Docker Hub registry has been verified.

Available memory is the primary resource constraint. Combined workload capacity will be evaluated during implementation.

### Application Licensing and Redistribution

**Assessment date:** December 20, 2026

**Status:** Conditionally Feasible

Chirpy was authored by Timothy Treem using Boot.dev instructional requirements and AI assistance.

All nine identified external Go modules use permissive primary licenses:

- MIT: 3 modules.
- BSD-3-Clause: 6 modules.

Boot.dev attribution and applicable third-party license notices will be preserved.

No licensing blocker has been identified. Distribution-specific obligations remain subject to verification before artifact publication.

### Application Operational Compatibility

**Assessment date:** December 20, 2026

**Status:** Feasible

Application baseline: Chirpy commit `99f9c95`.

- Application compilation successful.
- Existing authentication tests passed.
- Missing standard library import corrected.
- Bearer token test expectation corrected in accordance with RFC 6750.
- Dependency checksums updated without changing dependency versions.
- Application behavior unchanged.

- Existing PostgreSQL instance available and accepting connections.
- Required application database tables present.
- Native application startup successful.
- Health endpoint (`GET /api/healthz`) returned HTTP 200 OK with the expected response body.
- Application stopped following successful verification.

Native application feasibility established. Containerized execution will be verified during implementation.

## 3. Implementation Verification

### Chirpy Functional Baseline

**Verification date:** December 20, 2026
**Status:** Passed

| Operation | Expected HTTP Status | Actual | Result |
|---|---|---|---|
| Application health | 200 | 200 | Pass |
| User registration | 201 | 201 | Pass |
| User authentication | 200 | 200 | Pass |
| Authenticated chirp creation | 201 | 201 | Pass |
| Chirp retrieval | 200 | 200 | Pass |

Manual verification performed using curl and jq.

The retrieved chirp matched the created record, confirming
successful authenticated database writes and subsequent reads.

The representative application workflow is operational.
Exhaustive application testing is outside the project scope.

### Containerized Deployment Verification

**Verification date:** December 21, 2026
**Status:** Passed

- Multi-stage Chirpy and Goose migration images built successfully.
- Docker Compose configuration validated.
- Runtime credentials externalized and excluded from Git.
- PostgreSQL deployed with persistent storage and no published host port.
- PostgreSQL health check passed.
- All five database migrations applied successfully using Goose v3.24.3.

| Operation | Expected | Actual | Result |
|---|---|---|---|
| Application health | 200 | 200 | Pass |
| User registration | 201 | 201 | Pass |
| User authentication | 200 | 200 | Pass |

Initial containerized deployment is operational.
Database connectivity and application authentication verified.
Image hardening and automated deployment sequencing remain pending.

### Chirpy Runtime Security Verification

**Verification date:** December 22, 2026
**Status:** Passed

- Dedicated non-root runtime user and group configured.
- Actual application process UID and GID verified as 10001.
- Application executable and directories are not writable
  by the runtime identity.
- Application health and static content returned HTTP 200.
- Application container replaced without recreating PostgreSQL.

Non-root execution and application file permission
restrictions verified successfully.

### Goose Runtime Security Verification

**Verification date:** December 22, 2026
**Status:** Passed

- Dedicated non-root runtime user and group configured.
- Execution UID and GID verified as 10002.
- Executable, migration directory and representative SQL
  migration file verified as non-writable.
- Database connectivity and migration status verified.
- All five existing migrations reported as applied.

**Build incident:**

The initial image build failed during registry metadata
retrieval due to a credential retrieval error.

An unchanged build retry succeeded. No configuration
changes were required. The underlying root cause remains
unconfirmed.

Non-root execution and migration file permission
restrictions verified successfully.

### Container Runtime Security Controls

**Verification date:** December 22, 2026
**Status:** Passed

Additional security controls configured for Chirpy and Goose:

- All Linux capabilities dropped.
- New privilege acquisition prevented.
- Root filesystem mounted read-only.

Kernel-level verification confirmed:

- All five capability masks contained zero values.
- NoNewPrivs was set to 1.
- Root filesystem mount options indicated read-only access.

Chirpy verification was performed against the running
application process. Goose security verification was
performed using temporary containers with the migration
service configuration.

Functional verification:

- Chirpy health and static content returned HTTP 200.
- Goose successfully connected to PostgreSQL and reported
  all five existing migrations as applied.
- PostgreSQL configuration remained unchanged.

All configured runtime security controls were verified
without compromising the tested workload functionality.

### Initial Continuous Integration Verification

**Verification date:** December 22, 2026
**Status:** Passed

GitHub Actions workflow #1 completed successfully.

- Runner: Ubuntu 24.04.5 LTS.
- Go version: 1.24.5, derived from app/go.mod.
- Repository checkout completed.
- Chirpy compilation passed.
- Existing authentication package tests passed.
- Main application and database packages contained no test files.
- Workflow completed in 32 seconds.
- Compilation step: 11 seconds.
- Testing step: 3 seconds.
- Initial Go dependency cache was created successfully.

The workflow independently verifies application compilation
and existing automated tests on GitHub-hosted infrastructure.

Container builds, security gates and artifact publication
remain outside this initial workflow's scope.

### Automated Secret Detection Verification

Verified December 22, 2026.

- Gitleaks v8.30.1 installed with SHA-256 integrity verification.
- GitHub Actions scanned 17 commits and approximately 288.75 KB
  of Git history in 212 ms.
- No secrets were detected.
- Subsequent compilation and automated tests passed.
- Total workflow duration: 19 seconds.
- Build and test job duration: 16 seconds.

Controlled failure testing used an isolated local Git repository
and fabricated credentials.

Two initial test fixtures failed to trigger detection.
Investigation established that the first matched an explicit
allowlist and the second contained characters outside the
AWS detection rule.

A corrected fixture successfully triggered historical secret
detection after its removal from the current source.

- Three commits containing additions scanned.
- One historical secret detected.
- Scanner exit code: 1.
- No credential value exposed in diagnostic output.
- No changes to Horizon-01 source or Git history.

The scanner's local failure behavior was verified.
Hosted workflow failure propagation and detailed finding
diagnostics were not independently exercised.

### Go Toolchain Maintenance

Date: December 22, 2026

The Go toolchain was upgraded to 1.27.5 to maintain
toolchain support and enable current vulnerability scanning.

- Local toolchain upgraded from 1.27.4.
- Application and container builders upgraded from 1.24.5.
- Official toolchain download checksum verified.
- Previous local installation retained for rollback.
- Application dependency versions unchanged.
- Native compilation and fresh automated tests passed.
- Chirpy image rebuilt successfully in 298.8 seconds.
- Goose image rebuilt successfully in 310.0 seconds.
- All five existing database migrations verified.
- Chirpy health endpoint verification passed.

A WSL catastrophic failure interrupted the initial Goose
build. WSL and Docker Desktop were restarted, project state
was verified, and the build was successfully repeated.

The underlying infrastructure failure remains unconfirmed.
No source changes or completed Chirpy build were lost.

Hosted CI run 51115074616 passed at commit 2875648,
confirming Go 1.27.5, successful compilation and
automated tests.

### Automated Dependency Vulnerability Detection

Date: December 22, 2026

Govulncheck v1.11.0 was installed and verified with
Go 1.27.5 and the official Go vulnerability database.

Local and hosted CI scans reported:
- 0 reachable vulnerabilities.
- 0 affected imported packages.
- 19 non-reachable module vulnerabilities, all in
  golang.org/x/crypto v0.41.0.

The non-reachable findings were reported without
blocking compilation or automated tests.

Hosted GitHub Actions run 51121777816 passed at
commit 6401dba.

Daily reassessment is configured for 06:17 UTC.
Scheduled execution and hosted blocking behavior
have not yet been independently verified.

Dependency remediation was deferred to a separate
preventive maintenance task.

### Controlled Dependency Vulnerability Verification

Govulncheck v1.11.0 was tested against an isolated
temporary Go module using golang.org/x/text v0.3.7.

The initial test called language.Parse and reported
one package-level and two module-level vulnerabilities,
with no reachable vulnerabilities. Exit code: 0.

The second test replaced the function call with
language.ParseAcceptLanguage. Govulncheck identified
GO-2022-1059 as reachable and reported the corresponding
call trace. Exit code: 3.

Both results support the established vulnerability
detection policy: report non-reachable findings and
block reachable vulnerabilities.

Scanner exit behavior was verified locally.
Hosted CI failure propagation was not directly tested.

The temporary module was removed. No vulnerable
dependencies were introduced into Horizon 01.

### Static Code Analysis and Quality Gate Verification

SonarQube Cloud analysis was integrated into the existing
CI workflow using the verified v8.5.1 scanner action.

GitHub Actions run #12 successfully completed analysis
and passed the standard Sonar way quality gate.

The Go coverage report was generated and imported successfully.

Overall code baseline:

- Security: C (1 medium-impact issue).
- Reliability: E (1 blocker and 3 medium-impact issues).
- Maintainability: A (0 issues).
- Coverage: 4.6%.
- Duplication: 4.8%.

All five findings were reviewed:

- Goose dependency reproducibility: retain the pinned
  installation and document the reproducibility limitation.
- Unconditional SQL deletion: intentional development
  functionality. Source inspection confirmed the platform
  safeguard. Runtime verification returned HTTP 403 Forbidden
  when the reset endpoint was invoked in production mode.
- Missing HTML DOCTYPE, language attribute and title:
  remediation deferred as outside the current project scope.

The PL/SQL analyzer reported a missing data dictionary.
The application uses PostgreSQL; no Oracle-specific
configuration was introduced.

All findings remain visible in SonarQube Cloud.
No findings were suppressed or quality criteria weakened.

Successful quality gate evaluation was verified.
Failure-path enforcement has not yet been exercised.

### Container Image Vulnerability Scanning

Initial verification — December 23, 2026

- Git commit: 7494bbe
- GitHub Actions run: 51340319328
- Workflow duration: 3 minutes, 43 seconds.
- Existing CI checks and both container image builds passed.
- Both lower-severity vulnerability reports completed.
- Chirpy's blocking scan identified:
  - Debian packages: 1 critical and 11 high findings.
  - Go dependencies: 10 high findings.
- Trivy returned exit code 1, failing the workflow.
- The subsequent Goose blocking scan was skipped.

The security gate correctly prevented the workflow from
advancing. The container images built successfully, but
Chirpy did not satisfy the vulnerability acceptance policy.

Remediation and subsequent verification are pending.

#### Remediation Attempt 1 — Debian Runtime Upgrade

- Changed the Chirpy runtime base from debian:bookworm-slim
  to debian:trixie-slim.
- Container build completed successfully in 28.8 seconds.
- Local OS vulnerability scan used Trivy 0.70.0.
- Critical findings decreased from 1 to 0.
- High findings increased from 11 to 52.
- The candidate image did not satisfy the security policy.

The runtime upgrade was insufficient to resolve the
blocking vulnerability findings.

#### Remediation Attempt 2 — Distroless Runtime

- Replaced Debian Slim with distroless/base-debian12:nonroot.
- Preserved dynamic linking and nonroot execution.
- Container build and application health check passed.
- Trivy detected seven operating system packages.
- Blocking OS findings decreased to three high and zero critical.
- Two findings have available fixes; one has no listed fix.

The minimal runtime reduced blocking OS findings by 75%
compared with the original Bookworm image but did not
satisfy the security policy.

#### Remediation Attempt 3 — Static Compilation

- Disabled CGO during Chirpy compilation.
- Replaced the runtime with distroless/static-debian12:nonroot.
- Container build and application health check passed.
- Preserved nonroot execution and runtime security controls.
- Trivy detected five operating system packages.
- Zero high or critical OS vulnerability findings.
- Persistent Trivy database cache successfully reused.

The candidate satisfied the OS vulnerability acceptance
policy without vulnerability suppressions or exceptions.

Database-backed functionality and Go dependency
vulnerability remediation remain pending.

#### Remediation Attempt 4 — Go Dependency Upgrade

- Upgraded golang.org/x/crypto from v0.41.0 to v0.55.0.
- Preserved unrelated dependency declarations.
- Uncached unit tests passed.
- Container image rebuilt successfully.
- Complete Trivy vulnerability scan passed:
  - Operating system: zero high or critical findings.
  - Go binary: zero high or critical findings.
- Application health endpoint returned HTTP 200.
- Database-backed chirp retrieval returned HTTP 200.

All 22 original blocking vulnerability findings were
eliminated without suppressions, policy exceptions,
or application source code modifications.

Chirpy satisfies the container vulnerability acceptance
policy locally. Hosted CI verification remains pending.

#### Goose — Initial Vulnerability Baseline

- Local Trivy scan identified 40 blocking findings.
- Operating system: 11 high and one critical.
- Go binary: 25 high and three critical.
- Runtime contains 88 operating system packages.
- Six Go dependencies contain blocking vulnerabilities.

Remediation will prioritize a supported upstream Goose
release and the minimal runtime strategy successfully
verified with Chirpy.

#### Goose — Remediation Attempt 1

- Upgraded Goose from v3.24.3 to v3.30.2.
- Disabled CGO during compilation.
- Adopted distroless/static-debian12:nonroot.
- Container build completed successfully.
- PostgreSQL connectivity and migration status verified.
- All five existing migration timestamps preserved.
- Operating system packages reduced from 88 to five.
- Zero high or critical OS vulnerability findings.
- Go binary findings reduced from 28 to one high.
- Total blocking findings reduced from 40 to one.

The remediation eliminated 97.5% of blocking findings
without suppressions or security policy exceptions.

Remaining vulnerability:
- CVE-2026-97044
- Module: golang.org/x/net
- Installed: v0.62.0
- Fixed: v0.64.0

The candidate does not yet satisfy the security policy.

#### Goose — Remediation Attempt 2

- Retained upstream Goose release v3.30.2.
- Modified the builder stage to compile from upstream source.
- Upgraded golang.org/x/net from v0.62.0 to v0.64.0.
- Preserved static compilation and the nonroot runtime.
- Container build completed successfully.
- Complete Trivy vulnerability scan passed:
  - Operating system: zero high or critical findings.
  - Go binary: zero high or critical findings.
- PostgreSQL connectivity and migration status verified.
- All five existing migrations remain applied.

All 40 original blocking findings were eliminated
without vulnerability suppressions or policy exceptions.

#### Combined Remediation Results

| Image | Initial Findings | Final Findings |
|---|---:|---:|
| Chirpy | 22 | 0 |
| Goose | 40 | 0 |
| Total | 62 | 0 |

Both custom container images satisfy the high and critical
vulnerability acceptance policy locally.

Hosted CI verification remains pending.

#### Hosted CI — SonarQube Quality Gate Failure

- Commit: 96e1c78
- Date: December 23, 2026
- Static analysis completed successfully.
- SonarQube quality gate failed with exit code 3.
- Finding: unpredictable dependency versions.
- Severity: Medium (Security).
- Location: app/Dockerfile.migrations, line 8.
- Cause: dependency resolution through go get during
  the container build.
- Subsequent container build and scanning steps were skipped.

This failure demonstrates that the SonarQube quality
gate correctly prevents pipeline progression when its
acceptance criteria are not satisfied.

Proposed remediation: preserve the updated Goose dependency
manifests in version control and enforce them during compilation.

No quality gate criteria will be weakened or bypassed.

#### SonarQube Quality Gate — Remediation

- Retrieved upstream Goose v3.30.2 in an isolated workspace.
- Resolved the required dependency upgrade outside the
  container build.
- Dependency changes:
  - golang.org/x/net: v0.62.0 to v0.64.0.
  - golang.org/x/crypto: v0.58.0 to v0.60.0.
- Preserved the reviewed go.mod and go.sum files in app/goose/.
- Removed go get from the migration Dockerfile.
- Enforced read-only module resolution using -mod=readonly.
- Container build completed successfully.
- Trivy reported zero high or critical findings in both
  the operating system and Go binary.
- PostgreSQL connectivity verified.
- All five existing migrations remain applied.

No vulnerability suppressions or quality gate exceptions
were introduced.

Hosted SonarQube verification remains pending.

#### Hosted CI — Successful Remediation Verification

- Date: December 23, 2026
- Commit: f487864
- GitHub Actions run: 19
- Run ID: 51362314366
- Total execution time: 3 minutes, 20 seconds.
- Gitleaks: passed.
- Govulncheck: passed.
- Go compilation and tests: passed.
- SonarQube quality gate: passed.
- Chirpy and Goose container builds: passed.
- Lower-severity vulnerability reporting: completed.
- Chirpy and Goose blocking Trivy scans: passed.

Nonfatal Trivy cache-save collisions occurred during
post-job cleanup without affecting pipeline success.

All 62 original blocking container vulnerability findings
were remediated without suppressions or policy exceptions.

Local remediation results were independently verified
by the hosted CI pipeline.

### Container Image Publication Verification

GitHub Actions workflow run #20 successfully completed all
security, build, testing, and image publication tasks.

- Source commit: `86905f1a05f6f2b1eb2f6159202cc6f21b9a0325`
- Workflow duration: 3 minutes, 59 seconds.
- Both container images passed their vulnerability gates.
- Both images were published to Docker Hub using the full
  source commit SHA as their version tag.
- Published image digests were captured and recorded in
  the authorized deployment manifest.

### Initial Production Deployment Verification

Date: December 23, 2026

The Ansible deployment playbook successfully deployed the
authorized release into the local simulated production environment.

Verification results:

- Ansible syntax validation passed.
- Seven tasks completed successfully with zero failures.
- Previous release loading was skipped as expected.
- Both authorized container images were pulled by digest.
- PostgreSQL remained healthy.
- Database migrations completed successfully.
- Chirpy was deployed using the published image digest.
- Independent HTTP health verification returned 200 OK.
- The existing PostgreSQL container was preserved.
- Last known healthy release state was successfully persisted.
- Local recovery state was verified as excluded from Git.

The deployment establishes a verified recovery baseline.
Automated rollback behavior remains pending controlled
failure verification.

#### Failure Notification

GitHub Actions automatically delivered email notifications
for both failed workflow executions.

The notifications were received while the operator was away
from the workstation, demonstrating that pipeline failures
can be communicated without continuous manual monitoring.

No additional notification infrastructure was required.

### Hosted Workflow Status Display Incident

**Date:** December 23, 2026

GitHub Actions run #21 appeared to stall during the
Chirpy container image build in the web interface.

Independent inspection confirmed that the workflow had
already completed successfully in 3 minutes, 59 seconds.

All verification and publication steps passed.

The apparent stall was consistent with stale workflow
status information. The underlying cause was not confirmed.

No workflow restart, source modification or infrastructure
remediation was required.

### Controlled Rollback Verification

**Date:** December 23, 2026

A second release published by GitHub Actions run #21 was
selected for a controlled deployment failure demonstration.

The deployment health-check URL was temporarily overridden
to reference a nonexistent endpoint. This induced an HTTP 404
response without modifying the application or container images.

The following outcomes were verified:

- Candidate image retrieval and deployment completed.
- Post-deployment health verification failed after retries.
- Ansible automatically initiated rollback.
- The previous healthy Chirpy image digest was restored.
- Application health returned HTTP 200.
- PostgreSQL remained healthy without container recreation.
- The last known healthy release record remained unchanged.
- Ansible reported the attempted deployment as failed despite
  successful recovery.
- No manual recovery intervention was required.

The authorized release manifest was subsequently restored to
match the running healthy release.

**Result:** PASS

Automatic rollback and recovery verification were successfully
demonstrated under controlled post-deployment health-check
failure conditions.

## 4. Operational Verification

**Final assessment:** December 23, 2026

| Capability | Result |
|---|---|
| Automated CI and application testing | Passed |
| Automated secret detection | Passed |
| Dependency vulnerability detection | Passed |
| Static analysis and quality gate enforcement | Passed |
| Container vulnerability scanning | Passed |
| Container vulnerability remediation | Passed |
| Versioned artifact publication | Passed |
| Automated production deployment | Passed |
| Application health verification | Passed |
| Controlled failure and automatic rollback | Passed |
| Independent recovery verification | Passed |
| Dependency and container maintenance | Passed |
| Pipeline failure notification | Passed |

Controlled local scanner tests verified blocking behavior.
Hosted failure propagation was independently demonstrated
for SonarQube and Trivy.

Monitoring, centralized logging, alerting, database backup
and restoration remain deferred.

All implemented Horizon 01 engineering objectives have
been successfully demonstrated.

## 5. Engineering Measurements

| Measurement | Observed Result |
|---|---|
| Initial CI workflow duration | 32 seconds |
| Successful security remediation workflow | 3m 20s |
| Successful artifact publication workflow | 3m 59s |
| Initial high and critical container findings | 62 |
| Blocking findings after remediation | 0 |
| Blocking finding reduction | 100% |
| Vulnerability suppressions introduced | 0 |
| Database migrations verified | 5 |
| Controlled rollback demonstrations | 1 successful |
| Post-recovery application health | HTTP 200 |

These measurements represent observed engineering results,
not formal service-level objectives or performance guarantees.

Formal reliability, resource utilization and recovery time
measurements are deferred to subsequent Horizon projects.

## 6. Reference

Detailed preliminary assessments are preserved in the `reference/comprehensive-architecture` Git branch.
