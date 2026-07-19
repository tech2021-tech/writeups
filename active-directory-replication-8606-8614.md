🇫🇷 **Français** · [🇬🇧 English](active-directory-replication-8606-8614.en.md)

# Réparer une réplication Active Directory morte sans reconstruire de contrôleur de domaine

> **Note.** Retour d'expérience générique, volontairement anonymisé : aucun nom d'organisation, aucune adresse IP, aucun nom d'hôte réel. Le but est de partager une **méthode de diagnostic et de remédiation** réutilisable.

## TL;DR

Une partition d'annuaire (`DomainDnsZones`) ne se répliquait plus depuis **plusieurs années**, bien au-delà de la durée de vie des objets supprimés (*tombstone lifetime*). Le réflexe courant — « on reconstruit le contrôleur de domaine » — était **inutile et risqué** : le cœur de l'annuaire (`Schema`, `Configuration`, `Domain`) était sain et il n'y avait **pas de rollback d'USN**. La bonne réponse a été de **re-héberger uniquement la partition applicative défaillante**, sans toucher au rôle de contrôleur de domaine.

## Symptômes

- Journaux `Directory Service` remplis d'événements **8606** et **8614**.
- `repadmin /replsummary` : échecs à répétition, `%% error` élevé sur **une seule** partition.
- Résolution DNS interne dégradée / incohérente selon le serveur interrogé.

## Étape 1 — Cadrer *quelle* partition est morte

La réplication est **par partition**. On isole le périmètre exact :

```powershell
repadmin /showrepl * /csv > showrepl.csv
repadmin /replsummary
dcdiag /v /c /e > dcdiag.txt
```

Ici, seules les tentatives sur **`DomainDnsZones`** échouaient, dernier succès datant de plusieurs années. Les partitions `Schema`, `Configuration` et `Domain` se répliquaient normalement. **Cœur de l'annuaire sain.**

## Étape 2 — Écarter les deux pièges qui poussent à tout reconstruire

1. **Rollback d'USN ?** → **Non**.
2. **Tombstone dépassé ?** Oui : la réplication normale ne repartira jamais seule → il faut **ré-amorcer** la partition.

Conclusion : **aucune raison de reconstruire le DC**. On cible la **seule partition malade**.

## Étape 3 — Sauvegarder, puis re-héberger la partition applicative

**Garde-fous d'abord** : sauvegarde **System State** ; **pas** de `/force` ni de réanimation aveugle d'objets *lingering* ; fenêtre de maintenance + plan de rollback.

```text
# Schéma conceptuel (à adapter, en fenêtre de maintenance) :
# 1. Confirmer un DC "source" avec une copie SAINE de DomainDnsZones.
# 2. Retirer le réplica de la partition défaillante (ntdsutil "partition management").
# 3. Ré-ajouter DomainDnsZones -> ré-amorçage depuis la source saine.
# 4. Laisser converger.
```

## Étape 4 — Vérifier la convergence

```powershell
repadmin /replsummary
dcdiag /test:replications
```

Critère de sortie : `replsummary` **vert**, résolution DNS cohérente partout.

## Ce que j'en retire

- **La réplication AD se raisonne par partition, pas en bloc.**
- **« Reconstruire le DC » est rarement la bonne première réponse.**
- **Diagnostiquer avant d'agir, sauvegarder avant de réparer, converger avant de refermer.**

---

*Rédigé par Baye Ousseynou FALL — Ingénieur Réseaux & Sécurité, infrastructures critiques.*
