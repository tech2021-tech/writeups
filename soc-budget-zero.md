🇫🇷 **Français** · [🇬🇧 English](soc-budget-zero.en.md)

# Un SOC à budget zéro pour infrastructure critique (Wazuh + n8n, human-in-the-loop)

> Retour d'expérience générique et anonymisé.

## Le problème

Beaucoup d'infrastructures critiques n'ont **aucune capacité de détection-réponse** : pas de SIEM, pas d'orchestration, un effectif réduit. Les solutions commerciales SIEM/SOAR sont souvent hors budget.

## L'approche : 100 % open source, semi-automatisée

- **SIEM — Wazuh** : collecte, décodeurs et règles sur mesure, rétention par politique ISM.
- **SOAR — n8n** : orchestration des playbooks, avec **approbation humaine** (*human-in-the-loop*).
- **Canal hors-bande** : notification + boutons Approuver / Rejeter (ex. Telegram).
- **Principe directeur** : aucune action destructrice sans validation humaine ; **audit** de chaque décision réinjecté au SIEM.

## Deux playbooks critiques (DNS, DHCP)

Détection (service critique arrêté) → enrichissement (statut, test témoin) → **approbation** → action (redémarrage) → vérification → **audit**. Testés de bout en bout, y compris le rejet.

## Garde-fous

- **Moindre privilège** : compte d'action dédié, sudoers restreint, clé SSH dédiée.
- **Filtrage par sévérité** : seules les alertes critiques déclenchent une demande d'approbation.
- **Résilience** : le SOC reste opérable même quand le service surveillé (DNS) tombe.

## Résultat

Une capacité de détection-réponse **exploitable par un seul analyste**, **sans coût de licence**, avec une **piste d'audit** complète.

👉 Lab associé : **[soc-wazuh-n8n](https://github.com/tech2021-tech/soc-wazuh-n8n)**

---

*Rédigé par Baye Ousseynou FALL — Ingénieur Réseaux & Sécurité, infrastructures critiques.*
