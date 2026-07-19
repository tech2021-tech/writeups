[🇫🇷 Français](active-directory-replication-8606-8614.md) · 🇬🇧 **English**

# Fixing a dead Active Directory replication without rebuilding a domain controller

> **Note.** Generic, deliberately anonymized war story: no organization name, no IP address, no real hostname. The goal is to share a reusable diagnosis-and-remediation method.

## TL;DR

A directory partition (`DomainDnsZones`) had stopped replicating for **years** — far beyond the tombstone lifetime. The common reflex — “let's rebuild the domain controller” — was **unnecessary and risky**: the directory core (`Schema`, `Configuration`, `Domain`) was healthy and there was **no USN rollback**. The right answer was to **re-host only the failing application partition**, without touching the DC role.

## Symptoms

- `Directory Service` log flooded with events **8606** and **8614** (“Inbound replication has been disabled because the source has not replicated in longer than the tombstone lifetime”).
- `repadmin /replsummary`: repeated failures, high `%% error` on a **single** partition.
- Internal DNS resolution degraded / inconsistent depending on the server queried.

## Step 1 — Scope *which* partition is dead

Replication is **per-partition**. Isolate the exact scope:

```powershell
repadmin /showrepl * /csv > showrepl.csv
repadmin /replsummary
dcdiag /v /c /e > dcdiag.txt
```

Here, only attempts on **`DomainDnsZones`** were failing, last success **years** ago. `Schema`, `Configuration` and `Domain` replicated fine. **The directory core is healthy.**

## Step 2 — Rule out the two traps that push you to rebuild

1. **USN rollback?** → **No**.
2. **Tombstone exceeded?** Yes: normal replication will never resume on its own → the partition must be **re-seeded**.

Conclusion: **no reason to rebuild the DC**. Target the **single sick partition**.

## Step 3 — Back up, then re-host the application partition

**Guardrails first**: **System State** backup; **no** `/force`, **no** blind lingering-object reanimation; maintenance window + written rollback plan.

```text
# Conceptual outline (adapt to your topology, in a maintenance window):
# 1. Confirm a "source" DC holding a HEALTHY copy of DomainDnsZones.
# 2. Remove the replica of the failing partition (ntdsutil "partition management").
# 3. Re-add DomainDnsZones -> re-seed from the healthy source.
# 4. Let replication converge.
```

## Step 4 — Verify convergence

```powershell
repadmin /replsummary
dcdiag /test:replications
```

Exit criteria: **green** `replsummary`, consistent internal DNS resolution everywhere.

## Takeaways

- **AD replication is reasoned per-partition, not as a block.**
- **“Rebuild the DC” is rarely the right first answer.**
- **Diagnose before acting, back up before fixing, converge before closing.**

---

*By Baye Ousseynou FALL — Network & Security Engineer, critical infrastructure.*
