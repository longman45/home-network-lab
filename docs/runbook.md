# Maintenance and recovery runbook

**Proposed checklist for the next maintenance window.** For results already observed, see the [validation register](validation-register.md). Keep device identifiers, logs and recovery material in private records.

## Before the window

- [ ] Define one change, affected users, maximum downtime, success criteria and a rollback deadline. Confirm local console access if networking fails.
- [ ] Capture the working link and bridge membership, routes, pool status, mounts, application health, DNS and one known user workflow per affected service.
- [ ] Identify every writable dataset, host path and database. Confirm the last usable independent backup. Defer destructive work if recovery depends on an untested copy.
- [ ] Quiesce writers using the supported application procedure. Check database archive listings and record the final consistent snapshot and source mount state.

## Change one layer at a time

- [ ] After hardware work, confirm device detection, carrier, speed, bridge membership and pool health before touching storage configuration.
- [ ] After a storage move, compare actual mount sources with the change plan. Keep the original datasets intact and prevent both copies accepting writes.
- [ ] Stop on a missing mount, new pool error, unexpected writer or missed deadline. Preserve logs and any new data. Reconcile writes before reverting to the known-good configuration. Never mount both copies over the same path.

## Trace a failed request

| Symptom | First check | Next decision |
|---|---|---|
| Host unreachable | Cable, carrier and bridge state | Once the link is up, check the client route and expected policy from the affected segment |
| Name fails | Compare client and monitor resolver results | If answers differ, fix the resolver path before changing TLS |
| Proxy responds but app fails | Check host bindings, certificate name and upstream response | If the upstream fails, inspect service logs, mounts and database readiness |
| Container exited | Compare expected lifecycle, exit code and restart history | Confirm one-shot completion or investigate a stopped persistent service |
| Monitor green but no alert | Trigger a controlled test and record delivery | Separate receiver acceptance from delivery to the intended device |

## Verify recovery points

- [ ] Check that a fresh snapshot exists after the next six-hour interval. Compare its time, dataset coverage and retention with the task definition.
- [ ] After the next scheduled replication, compare source and destination snapshot names, creation times and matching snapshot GUIDs. Check destination properties and task logs. Record the age of the newest usable copy.
- [ ] If pending, check schedule, source scope and eligible snapshot naming before changing the task. Preserve older recovery points.
- [ ] Restore a copy into an isolated test environment with production writes and outbound notifications disabled. Restore the database and corresponding files together. Verify representative records and attachments, measure elapsed time and record any gaps.
- [ ] Retain rollback copies until recovery checks pass and retention requirements are met. A second pool on this host still shares power, chassis and administrative risks.

## Reopen service

- [ ] Confirm DNS, TLS and login from an authorized client. Open a known photo, play a media sample and read a designated test record where applicable. Check persistent writes with disposable test data only.
- [ ] Recheck from an intended restricted client and confirm the expected denial. Verify monitoring recovery and actual alert receipt.
- [ ] Compare results with the baseline. Record elapsed downtime, exceptions, outstanding risks and the decision to accept or revert. If reverting, repeat the same application checks.

[Portfolio](../README.md) · [Migration case study](../projects/09-nvme-migration-and-recovery/README.md) · [Incident log](../projects/10-troubleshooting/README.md)
