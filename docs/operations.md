# Operations

The homelab is operated as a real system, but its reliability claims are kept proportional to the evidence. Monitoring is established. Local recovery exists. Complete disaster recovery does not.

## Monitoring

The observability stack combines three perspectives:

- **Prometheus and node_exporter** collect resource and operating-system metrics.
- **Grafana** provides dashboards for capacity and behaviour over time.
- **Uptime Kuma** checks whether internal applications and selected network services respond.

Alerts are delivered through a Discord webhook. This replaced an older notification path that had become stale while dependent services were being removed.

A remaining limitation is placement: the monitoring stack lives inside the same physical node as the applications. It can detect application failures, but an external monitor is still needed to detect total node, power, or site connectivity loss independently.

## Backup posture

The backup design has changed through several stages.

### Stage 1: configuration copies on the production disk

The first approach protected against accidental configuration edits but not physical disk failure.

### Stage 2: external storage

A later job created container snapshots, separate archives for bind-mounted data, and host configuration copies on external storage. A restore test exposed an important behaviour: container snapshots did not automatically include the bind-mounted application data, so recovery required both artifacts.

The external enclosure later failed after a power event. Its backup path stopped being a trustworthy target.

### Current interim stage (verified December 2026)

Scheduled backup jobs are active. A weekly job snapshots two high-value workloads, archives bind-mounted data separately, copies host configuration, retains two rotation sets, and sends failure notifications through two independent paths. During the read-only verification on 2026-12-01, job logs from late November showed a clean run with all steps returning success and roughly 24 GB of current artifacts.

Two limits still define this stage. Coverage is deliberately narrow: only the highest-value guests are in the weekly rotation, so most workloads would be rebuilt rather than restored. And every artifact still lands on the production disk itself, which makes this tier strong against bad configuration and broken containers but useless against loss of the internal NVMe. The external target described above awaits replacement hardware (the failed enclosure's successor), after which a full-coverage schedule and a restore test become possible.

Bind-mounted data still needs explicit inclusion; container snapshots alone are insufficient.

### What the current backup can and cannot claim

| Failure scenario | Current posture |
|---|---|
| Bad configuration or broken selected workload | Local recovery artifact available |
| Loss of the internal NVMe | Production and detected backup artifacts are lost together |
| Theft, fire, or site-wide loss | No complete offsite recovery path yet |
| Bind-mounted data | Must be included explicitly; container snapshots alone are insufficient |

The next acceptable milestone is not “a backup job ran.” It is a copy in a separate failure domain followed by a successful restore test.

## Periodic review (December 2026)

A read-only review of the whole node was completed in early December 2026: host configuration, every guest, and the published surface. It confirmed the strengths this document describes (uniform unprivileged workloads, working monitoring, a functioning interim backup tier) and surfaced a short list of consistency gaps now tracked as queued work rather than emergency fixes:

- the hypervisor-level firewall is disabled, leaving per-guest firewall flags inert;
- guest SSH policies vary, and the management plane has no second factor yet;
- published hostnames lack strict-transport-security headers, and a few names outlive their backends;
- automated security patching is inconsistent across less-visible guests;
- root filesystem and thin-pool headroom deserve attention as data grows.

None of these produced an incident. They are documented because "quiet" and "correct" are different claims.

## Updates and maintenance

Security-focused unattended upgrades are enabled on most host and guest systems. They reduce the delay for routine operating-system patches but do not replace deliberate maintenance for hypervisor, kernel, Docker, application, or database changes.

The preferred change sequence is:

1. identify the current state and dependency;
2. confirm that the relevant recovery artifact exists;
3. make one scoped change;
4. verify the intended behaviour and important access paths;
5. update the private runbook;
6. update public documentation only if the architecture or portfolio evidence changed.

This prevents a maintenance session from turning into an undocumented multi-service rewrite.

## Service lifecycle

Services are classified by use rather than by whether they still start:

- **Active:** regularly used or holding important data.
- **Parked:** retained in a reversible state but not routinely operated.
- **Retire:** going through controlled decommissioning.
- **Lab:** experimental and allowed to have a different failure tolerance.

Decommissioning includes data inventory, recovery decisions, dependency cleanup, and a reversible stop period before deletion. Removing an application also requires checking dashboards, proxy routes, DNS records, backup jobs, and notification consumers.

## Current operational risks

1. **Single physical node:** every workload shares host, power, and primary storage failure domains.
2. **Same-disk interim backup:** useful locally, insufficient for disk loss.
3. **No UPS:** an abrupt power loss can interrupt databases and storage writes.
4. **No external node monitor:** internal monitoring cannot independently observe a total host outage.
5. **Recovery coverage varies by dataset:** personal data, photographs, documents, and replaceable media do not have equal priorities or costs.

These risks drive the [roadmap](roadmap.md). New services and cluster experiments come after the recovery path becomes credible.
