# Horizon 01 — Operations

## Purpose

This document provides operational procedures for the Horizon 01 DevSecOps environment.

All commands are executed from the repository root unless otherwise specified.

## Deployment

### Prerequisites

- Docker and Docker Compose.
- Ansible.
- Access to Docker Hub.
- A local `.env` file containing `POSTGRES_PASSWORD`, `JWT_SECRET` and `POLKA_KEY`.

Runtime secrets must not be committed to version control.

### Release Authorization

The `deployment/release.yaml` manifest identifies the authorized release commit and immutable container image digests.

Review the release manifest and confirm successful CI/CD security gate results before authorizing deployment.

### Execute Deployment

```bash
ansible-playbook deployment/deploy.yaml
```

The playbook automatically:

1. Loads the previous healthy release record, if available.
2. Pulls the authorized container images.
3. Ensures PostgreSQL is healthy.
4. Applies database migrations.
5. Deploys Chirpy.
6. Verifies application health.
7. Records the successfully deployed release.

## Health Verification

Inspect running services and container image identities:

```bash
docker compose ps
```

Verify application availability:

```bash
curl -i http://localhost:8080/api/healthz
```

Expected response: HTTP 200 OK.

Inspect the last known healthy release:

```bash
cat deployment/.last-healthy.yaml
```

This file is maintained by Ansible and excluded from version control.

## Troubleshooting and Recovery

Inspect service logs:

```bash
docker compose logs --tail=100 chirpy postgres
```

Review Ansible execution output to identify failed deployment tasks.

### Automatic Rollback

When deployment fails, Ansible attempts to restore the previous healthy application image and verify its health.

Successful recovery does not change the failed deployment outcome into a successful one.

If no previous healthy release exists, or recovery verification fails, operator intervention is required.

Database migrations are not automatically reversed. Releases must maintain compatibility with the existing database schema.

### Controlled Rollback Verification

In the simulated production environment, select a different verified release in the release manifest and execute:

```bash
ansible-playbook deployment/deploy.yaml \
  -e 'deployment_health_url=http://localhost:8080/api/rollback-test-nonexistent'
```

The intentionally invalid health-check endpoint triggers automatic rollback.

Verify the restored image identity, application health and unchanged last known healthy release record.

Restore the authorized release manifest to match the healthy running release after the demonstration.

## Maintenance

GitHub Actions performs scheduled daily CI and security reassessment.

Review failed workflow notifications and investigate security findings before authorizing affected releases.

Scheduled reassessment does not automatically publish or deploy replacement images.

## Deferred Operational Capabilities

The following capabilities remain outside the implemented Horizon 01 scope:

- Centralized monitoring, logging and alerting.
- Automated database backup and restoration.
- Scheduled deployment reconciliation.
- Advanced operational performance and reliability measurement.

These capabilities will be addressed through subsequent Horizon projects.
