[🇫🇷 Français](soc-budget-zero.md) · 🇬🇧 **English**

# A zero-budget SOC for critical infrastructure (Wazuh + n8n, human-in-the-loop)

> Generic, anonymized war story.

## The problem

Many critical infrastructures have **no detection-and-response capability**: no SIEM, no orchestration, a small team. Commercial SIEM/SOAR solutions are often out of budget.

## The approach: 100% open source, semi-automated

- **SIEM — Wazuh**: collection, custom decoders and rules, ISM-based retention.
- **SOAR — n8n**: playbook orchestration with **human approval** (*human-in-the-loop*).
- **Out-of-band channel**: notification + Approve / Reject buttons (e.g. Telegram).
- **Guiding principle**: no destructive action without human validation; an **audit** of every decision fed back to the SIEM.

## Two critical playbooks (DNS, DHCP)

Detection (critical service down) → enrichment (status, canary test) → **approval** → action (restart) → verification → **audit**. Tested end-to-end, including rejection.

## Guardrails

- **Least privilege**: dedicated action account, restricted sudoers, dedicated SSH key.
- **Severity filtering**: only critical alerts trigger an approval request.
- **Resilience**: the SOC stays operable even when the monitored service (DNS) is down.

## Outcome

A detection-and-response capability **operable by a single analyst**, with **no license cost**, and a complete **audit trail**.

👉 Related lab: **[soc-wazuh-n8n](https://github.com/tech2021-tech/soc-wazuh-n8n)**

---

*By Baye Ousseynou FALL — Network & Security Engineer, critical infrastructure.*
