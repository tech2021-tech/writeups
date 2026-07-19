# Réparer une réplication Active Directory morte sans reconstruire de contrôleur de domaine

> **Note.** Retour d'expérience générique, volontairement anonymisé : aucun nom d'organisation, aucune adresse IP, aucun nom d'hôte réel. Le but est de partager une **méthode de diagnostic et de remédiation** réutilisable.

## TL;DR

Une partition d'annuaire (`DomainDnsZones`) ne se répliquait plus depuis **plusieurs années**, bien au-delà de la durée de vie des objets supprimés (*tombstone lifetime*). Le réflexe courant — « on reconstruit le contrôleur de domaine » — était **inutile et risqué** : le cœur de l'annuaire (`Schema`, `Configuration`, `Domain`) était sain et il n'y avait **pas de rollback d'USN**. La bonne réponse a été de **re-héberger uniquement la partition applicative défaillante**, sans toucher au rôle de contrôleur de domaine.

## Symptômes

- Journaux `Directory Service` remplis d'événements **8606** et **8614** (« la réplication entrante a été désactivée car le partenaire est absent depuis plus longtemps que la durée de vie des objets supprimés »).
- `repadmin /replsummary` : échecs à répétition, `%% error` élevé sur **une seule** partition.
- Résolution DNS interne dégradée / incohérente selon le serveur interrogé.

## Étape 1 — Cadrer *quelle* partition est morte (et pas les autres)

L'erreur classique est de traiter « l'AD » comme un bloc. Or la réplication est **par partition**. On isole le périmètre exact :

```powershell
repadmin /showrepl * /csv > showrepl.csv     # vue par partition + partenaire + dernier succès
repadmin /replsummary
dcdiag /v /c /e > dcdiag.txt
```

Ici, seules les tentatives sur **`DomainDnsZones`** échouaient (dans les deux sens), avec un **dernier succès datant de plusieurs années**. Les partitions `Schema`, `Configuration` et `Domain` se répliquaient normalement. **Diagnostic clé : problème circonscrit à une partition applicative, cœur de l'annuaire sain.**

## Étape 2 — Écarter les deux pièges qui poussent à tout reconstruire

1. **Y a-t-il un rollback d'USN ?** (restauration non supportée d'un DC → corruption silencieuse.) On contrôle `dcdiag`, l'état du service et l'absence d'invalidation d'`invocationId`. → **Non**.
2. **Le tombstone est-il dépassé ?** Oui, largement. La réplication *normale* ne repartira donc jamais seule sur cette partition : il faut la **ré-amorcer**.

Conclusion : **aucune raison de reconstruire le DC** (opération longue et risquée : transfert FSMO, DNS, GPO…). On cible la **seule partition malade**.

## Étape 3 — Sauvegarder, puis re-héberger la partition applicative

**Garde-fous d'abord** (non négociables) :

- Sauvegarde **System State** du/des DC concernés avant toute action.
- **Pas** de `repadmin /replicate ... /force`, **pas** de réanimation aveugle d'objets *lingering*.
- Fenêtre de maintenance + plan de rollback écrit.

Une partition applicative comme `DomainDnsZones` peut être **retirée puis ré-ajoutée** en réplica sur le DC affecté. En repartant d'une copie saine détenue par un partenaire à jour, elle se **ré-amorce proprement**, sans reconstruire le DC :

```text
# Schéma conceptuel (à adapter, en fenêtre de maintenance) :
# 1. Confirmer un DC "source" détenant une copie SAINE et à jour de DomainDnsZones.
# 2. Sur le DC défaillant : retirer le réplica de la partition défaillante
#    (ntdsutil "partition management").
# 3. Ré-ajouter le réplica de DomainDnsZones -> ré-amorçage depuis la source saine.
# 4. Laisser la réplication converger.
```

> ⚠️ Les commandes exactes (`ntdsutil`, gestion des partitions) dépendent de la topologie. Testez sur une maquette avant la prod, gardez la sauvegarde System State à portée.

## Étape 4 — Vérifier la convergence

```powershell
repadmin /replsummary          # objectif : 0 échec sur DomainDnsZones
repadmin /showrepl
dcdiag /test:replications
```

Critère de sortie : `replsummary` **vert**, dernier succès **récent** sur toutes les partitions, résolution DNS interne cohérente quel que soit le serveur interrogé.

## Ce que j'en retire

- **La réplication AD se raisonne par partition, pas en bloc.** Un `DomainDnsZones` mort ≠ un annuaire mort.
- **« Reconstruire le DC » est rarement la bonne première réponse** : coûteux, risqué, souvent disproportionné.
- **Diagnostiquer avant d'agir, sauvegarder avant de réparer, converger avant de refermer.** Une panne vieille de plusieurs années se résout en heures quand on cible la bonne cause.

---

*Rédigé par Baye Ousseynou FALL — Ingénieur Réseaux & Sécurité, infrastructures critiques.*
