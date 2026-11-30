---
title: Sprint Backlog — PGDigital
type: backlog
status: active
created: 2026-11-18
updated: 2026-11-30
tags:
  - agile
  - scrum
  - backlog
---

# Sprint Backlog — PGDigital

## 1. Cadre du sprint proposé

Ce document décrit le premier lot proposé. Les dates, participants, capacité et engagements doivent être confirmés par le propriétaire et l'équipe avant lancement.

| Information | Valeur |
| --- | --- |
| Sprint | À attribuer |
| Produit | PGDigital |
| Date de début | À confirmer |
| Date de fin | À confirmer |
| Durée | À confirmer |
| Participants | Product, Engineering et Design à affecter |
| Capacité | À estimer |
| Références | [Product Backlog](Scrum%20Product%20Backlog.md), [Roadmap](Roadmap.md), [Matrice](../Analyse%20Conception/Matrice.md), [Tasks](../Analyse%20Conception/Tasks.md) |

### Objectif du sprint proposé

Revalider l'état réel des fonctions existantes et sécuriser la valeur la plus urgente du parcours: l'honnêteté du contact, la cohérence du repli, l'accessibilité de base et la traçabilité des écarts.

**Limite Scrum:** ce sprint reste une proposition tant que son objectif, sa capacité et ses dates ne sont pas validés.

## 2. Capacité et contraintes

| Personne / compétence | Disponibilité | Contraintes | Impact |
| --- | --- | --- | --- |
| Product Owner / propriétaire | À confirmer | Décisions éditoriales et validation des preuves | Bloque DEC-01, DEC-02 et les contenus |
| Engineering | À confirmer | Aucun envoi réel sans accord; accès fournisseur limité | Bloque la recette en production |
| Design / accessibilité | À confirmer | Mesures et test lecteur d'écran à planifier | Bloque U01 et U02 |
| Infrastructure | À confirmer | GitHub Pages ne garantit pas tous les en-têtes | Bloque S03 et une éventuelle CSP |

**Capacité totale:** à estimer après affectation.

## 3. Éléments sélectionnés

| ID | Élément | Priorité | Estimation | Résultat attendu | Statut |
| --- | --- | --- | --- | --- | --- |
| DEF-01 | Succès métier du contact | P1 | À estimer | Réponses simulées sans faux succès | Planifié proposé |
| DEF-02 | Initialisation sûre du formulaire | P1 | À estimer | Aucun GET ni donnée exposée; repli conservé | Planifié proposé |
| DEF-03 | Brouillon, file et stockage | P1 | À estimer | Stockage et vidanges résistants aux erreurs | Planifié proposé |
| DEF-04 | Confidentialité du contact | P1 | À estimer | Règle de conservation et notice décidées | Planifié proposé |
| DEF-05 | HTML, JSON et social cohérents | P2 | À estimer | Repli aligné et liens génériques retirés | Planifié proposé |
| US-01 | Navigation clavier de base | P1 | À estimer | Structure, focus, menu Échap et noms accessibles | Planifié proposé |
| TS-01 | Inventaire des dépendances | P1 | À estimer | Versions, licences, doublons et avis confirmés | Planifié proposé |

Le propriétaire peut retirer DEF-01 à DEF-04 si les contraintes du fournisseur ou de confidentialité ne sont pas assez avancées; ils ne doivent pas être remplacés par des promesses non vérifiées.

## 4. Plan de travail

### DEF-01 — Succès métier du contact

**Contribution à l'objectif:** démontrer que le formulaire annonce uniquement un résultat conforme.

| Tâche | État | Preuve attendue | Responsable |
| --- | --- | --- | --- |
| Identifier le format métier réel de la réponse Web3Forms | À planifier | Exemple JSON ou documentation fournisseur confirmée | Engineering |
| Intercepter les réponses positive, négative et mal formée | À planifier | Cas HTTP sans envoi réel | Engineering |
| Afficher des statuts honnêtes sans supprimer le brouillon trop tôt | À planifier | Captures ou assertions du scénario | Engineering |
| Mettre à jour MR-18 et Tasks | À planifier | Statut et recette documentés | Product/Engineering |

### DEF-02 — Initialisation sûre

**Contribution à l'objectif:** éviter toute soumission de données dans l'URL et rendre le parcours résilient.

| Tâche | État | Preuve attendue | Responsable |
| --- | --- | --- | --- |
| Empêcher toute soumission native avant configuration connue | À planifier | Aucun GET après soumission | Engineering |
| Test JSON lent, absent et invalide | À planifier | Page utile et moyen de contact disponible | Engineering |
| Vérifier le nombre de gestionnaires enregistrés | À planifier | Un seul gestionnaire actif | Engineering |
| Tester timeout et réactivation du bouton | À planifier | Bouton réactivé dans tous les cas | Engineering |

### DEF-03 — Brouillon, file et stockage

**Contribution à l'objectif:** conserver les messages sans faux succès ni perte silencieuse.

| Tâche | État | Preuve attendue | Responsable |
| --- | --- | --- | --- |
| Tester stockage interdit et saturé | À planifier | État explicite sans faux stockage | Engineering |
| Tester 400, 429, 503, timeout et file pleine | À planifier | Message conservé ou limitation annoncée | Engineering |
| Sérialiser les vidanges et tester les onglets | À planifier | Aucun doublon observé | Engineering |
| Ajouter les moyens d'effacement et d'annulation retenus | À planifier | Action visible testée | Engineering/Design |

### DEF-04 — Confidentialité du contact

**Contribution à l'objectif:** rendre la collecte locale compréhensible et maîtrisable.

| Tâche | État | Preuve attendue | Responsable |
| --- | --- | --- | --- |
| Valider responsable, finalité, destinataire et durée | À planifier | Décision propriétaire enregistrée | Product/Owner |
| Décider effacement, expiration et consentement à la sauvegarde | À planifier | Règle documentée | Product/Owner |
| Ajouter la notice près du formulaire | À planifier | Texte, lien et comportement validés | Engineering/Design |
| Revalider les conditions du fournisseur | À planifier | Restrictions, quotas et données consignés | Owner/Engineering |

### DEF-05 — HTML, JSON et social cohérents

**Contribution à l'objectif:** préserver un repli honnête et cohérent.

| Tâche | État | Preuve attendue | Responsable |
| --- | --- | --- | --- |
| Comparer contenus JSON et HTML | À planifier | Divergences répertoriées | Engineering |
| Retirer les profils sociaux génériques | À planifier | Aucun profil non approuvé dans le repli | Engineering |
| Valider le destinataire de secours | À planifier | `mailto:` cohérent avec la configuration | Owner/Engineering |
| Mettre à jour README et documentation | À planifier | Références alignées | Engineering |

### US-01 — Navigation clavier de base

**Contribution à l'objectif:** améliorer l'accessibilité sans attendre une refonte complète.

| Tâche | État | Preuve attendue | Responsable |
| --- | --- | --- | --- |
| Ajouter les repères sémantiques prioritaires | À planifier | `main`, `h1`, liens d'évitement vérifiés | Engineering/Design |
| Ajouter les noms accessibles des contrôles de menu et Owl | À planifier | Noms et états inspectables | Engineering/Design |
| Implémenter Échap avec restitution du focus | À planifier | Parcours clavier enregistré | Engineering |
| Exécuter le test zoom 200 % et mobile | À planifier | Aucun piège ni chevauchement | Engineering/Design |

### TS-01 — Inventaire des dépendances

**Contribution à l'objectif:** éviter une maintenance fondée sur des versions ou licences inconnues.

| Tâche | État | Preuve attendue | Responsable |
| --- | --- | --- | --- |
| Inventorier les scripts, styles, versions et licences | À planifier | Liste cohérente avec les ressources chargées | Engineering |
| Identifier jQuery en double et les ressources inutiles | À planifier | Aucun doublon chargé | Engineering |
| Examiner les avis applicables | À planifier | Résultat documenté | Engineering |
| Retester navigation, carrousels, responsive et contact | À planifier | Recette commune passée | Engineering |

## 5. Suivi de l'avancement

| Date | Travail terminé / restant | Écart ou blocage | Adaptation |
| --- | --- | --- | --- |
| À renseigner | À renseigner | Aucune donnée Scrum n'est encore disponible | Sprint proposé à valider |

## 6. Blocages et dépendances

| Blocage / dépendance | Impact | Responsable du suivi | Prochaine action | Statut |
| --- | --- | --- | --- | --- |
| Dates, participants et capacité absents | Aucun sprint ne peut être engagé | Product Owner à confirmer | Organiser la planification | Ouvert |
| Format exact de succès Web3Forms non revalidé | Bloque DEF-01 | Engineering | Relever la réponse via une recette simulée/documentée | Ouvert |
| Décision de conservation des données absente | Bloque DEF-04 | Owner / juriste compétent si nécessaire | Valider finalité, durée et effacement | Ouvert |
| Profils sociaux réels absents | Bloque M01 | Propriétaire | Fournir les profils ou accepter leur retrait | Ouvert |
| Versions ou avis tiers non inventoriés | Bloque TS-01 | Engineering | Produire l'inventaire | Ouvert |

## 7. Changements et report

| Élément | Changement / motif | Impact | Suite |
| --- | --- | --- | --- |
| Aucun | Aucun sprint lancé | Aucun engagement n'est créé | Conserver les éléments dans le Product Backlog |

## 8. Revue proposée

- **Incrément attendu:** comportement de contact plus sûr, repli aligné, premiers correctifs d'accessibilité et inventaire technique vérifié.
- **Parties prenantes à convier:** propriétaire, Product, Engineering, Design.
- **Preuves attendues:** captures/vidéos de recettes simulées, résultats HTML/JS, liste des dépendances et décisions consignées.
- **Éléments non terminés:** remis dans le Product Backlog avec motif et suite.

Aucun envoi réel ou test de production ne doit être exécuté sans accord explicite du propriétaire.

## 9. Rétrospective

| Observation | Décision d'amélioration | Responsable | Statut |
| --- | --- | --- | --- |
| À renseigner après le sprint | À définir | Scrum Team | À faire |

## 10. Vérification de la définition de fini

- [ ] Critères d'acceptation des éléments terminés satisfaits.
- [ ] `node --check` exécuté sur les scripts modifiés.
- [ ] `html-validate` exécuté si le balisage change.
- [ ] HTTP et `file://` testés pour les modifications de contenu ou de JSON.
- [ ] Six ancres, menu, carrousels et responsive retestés si concernés.
- [ ] Formulaire testé avec des réponses simulées, sans envoi réel.
- [ ] Matrice, Tasks, documentation technique et README mis à jour.
- [ ] Aucun élément terminé n'est déclaré conforme au-delà des preuves disponibles.

**Définition de fini détaillée:** [Matrice des règles](../Analyse%20Conception/Matrice.md), [Product Backlog](Scrum%20Product%20Backlog.md), [Tasks](../Analyse%20Conception/Tasks.md).

## 11. Validation

| Personne / rôle | Validation / remarques | Date |
| --- | --- | --- |
| Product Owner à confirmer | À valider | À confirmer |
| Owner du portfolio | À valider | À confirmer |
| Engineering | À valider | À confirmer |

| Version | Date | Auteur | Modifications |
| --- | --- | --- | --- |
| 0.1 | 2026-11-18 | Template | Création initiale |
| 1.0 | 2026-11-30 | Copilot | Remplacement du template par le lot de revalidation proposé pour PGDigital |
