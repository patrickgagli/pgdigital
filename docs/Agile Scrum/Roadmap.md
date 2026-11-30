---
title: Feuille de route — PGDigital
type: roadmap
status: active
created: 2026-11-18
updated: 2026-11-30
tags:
  - agile
  - scrum
  - roadmap
---

# Feuille de route — PGDigital

## 1. Contexte et vision

**Contexte :** PGDigital est un portfolio statique à page unique publié sur GitHub Pages. La base fonctionnelle existe déjà, mais plusieurs points restent à valider: le résultat réel des soumissions du formulaire, la confidentialité du stockage local, l'accessibilité, les dépendances tierces, les performances, la cohérence du repli HTML/JSON et le repositionnement DevOps.

**Vision :** proposer un portfolio DevOps accessible, crédible et fiable, fondé sur des compétences et études de cas approuvées, tout en conservant un déploiement statique simple sans backend.

**Documents de référence :**

- [PRD](../Analyse%20Conception/PRD.md)
- [Cahier des charges](../Analyse%20Conception/Cahier%20des%20charges.md)
- [Analyse des besoins](../Analyse%20Conception/Analyse%20des%20besoins.md)
- [Matrice des règles](../Analyse%20Conception/Matrice.md)
- [Tasks et suivi d'audit](../Analyse%20Conception/Tasks.md)
- [Product Backlog](Scrum%20Product%20Backlog.md)

## 2. Objectifs et indicateurs

| ID | Objectif | Résultat attendu | Indicateur de réussite | Source |
| --- | --- | --- | --- | --- |
| OBJ-01 | Fiabiliser le contact | Aucun rejet ou échec n'est annoncé comme une acceptation confirmée. | Réponse positive, `success:false`, JSON invalide, 400/429/503 et timeout passent les recettes définies. | F01, F02, F03 |
| OBJ-02 | Encadrer les données locales | Le visiteur comprend et maîtrise la sauvegarde du brouillon et de la file. | Notice validée, effacement, expiration et annulation testés. | S02 |
| OBJ-03 | Finaliser la cohérence du site | HTML de repli, JSON, liens sociaux, README et configuration restent alignés. | Aucun profil générique ni donnée divergente sans validation. | M01 |
| OBJ-04 | Améliorer l'accessibilité | Navigation clavier, structure, contraste et mouvement respectent les objectifs documentés. | Contrastes mesurés, parcours clavier complet, lecteur d'écran testé, zoom 200 %. | U01, U02, U03 |
| OBJ-05 | Réduire les risques techniques | Dépendances inventoriées et ressources tierces encadrées. | Aucun avis applicable non traité; CSP, SRI ou hébergement évalués. | S01, S03 |
| OBJ-06 | Préserver les performances | Chargement plus léger sans régression des parcours. | Images réduites; objectifs LCP 2,5 s, INP 200 ms et CLS 0,1 suivis mais non réputés déjà atteints. | P01, P02 |
| OBJ-07 | Étayer le positionnement | Les compétences et projets présentés sont approuvés et publiables. | Chaque affirmation possède une preuve ou classification validée; aucune étude de cas sensible n'est publiée. | MR-35 à MR-38 |

## 3. Principes et limites

- Aucun ordre calendaire n'est approuvé tant que les personnes, la capacité et les dates ne sont pas définies.
- Commencer par revalider les constats d'audit sur la révision courante avant de les corriger ou les clôturer.
- Ne publier aucune compétence, étude de cas ou résultat DevOps sans validation du propriétaire.
- Conserver l'architecture statique, le rendu HTTP/JSON et le repli `file://`.
- Ne pas intégrer le consentement aux cookies sans décision produit, bandeau HTML et API compatible.
- Les critères P1/P2/P3 proviennent du suivi d'audit; ils ne constituent pas une échelle CVSS.
- Toute livraison doit exécuter les validations de syntaxe et HTML puis les recettes navigateur applicables.

## 4. Vue d'ensemble par horizon

| Horizon | Objectif | Initiatives majeures | Jalon de sortie |
| --- | --- | --- | --- |
| Court terme — revalidation | Vérifier l'état réel du dépôt | Revalider F01-F03, M01, S01-S03, U01-U04, P01-P02; actualiser la matrice et les tâches | Chaque constat est confirmé, corrigé ou clôturé avec une preuve |
| Court terme — fiabilité | Stabiliser contact et données | Succès métier Web3Forms, initialisation indépendante, stockage robuste, confidentialité | Aucun succès trompeur, aucune perte silencieuse |
| Moyen terme — accès | Corriger l'accessibilité structurante | Contrastes, structure, clavier, menu, mouvement réduit | Parcours clavier et dimensions documentées validés |
| Moyen terme — contenu | Montrer une offre DevOps étayée | Validation du public, compétences, projets, études de cas, JSON et HTML | Contenu approuvé et cohérent en HTTP et `file://` |
| Moyen terme — maintenance | Réduire les risques techniques | Dépendances, CDN, images, démarrage, CSP et politiques d'hébergement | Inventaire et recettes documentés |
| Long terme — visibilité | Renforcer la confiance et le référencement | Réalisations, CTA, métadonnées sociales, sitemap et robots | Ressources de partage et informations publiques validées |

## 5. Détail des phases

### Phase 1 — Revalider l'état

**Période indicative :** prochaine étape, non datée  
**Statut :** à planifier

| Initiative | Besoin lié | Résultat attendu | Priorité |
| --- | --- | --- | --- |
| Comparer les constats d'audit avec la révision courante | Évite les corrections sur des problèmes déjà résolus | Tous les identifiants F01-F03, M01, S01-S03, U01-U04, P01-P02 portent un état actuel | P1 |
| Revalider le formulaire sans envoi réel | Fiabilité du parcours contact | Cas positifs, négatifs, réseau, stockage et timeout documentés | P1 |
| Vérifier HTML, JSON, social, navigation et responsive | Préserver les fonctions livrées | Recette commune exécutée à 1440 × 900, 390 × 844, 320 px et zoom 200 % | P1 |

**Jalon de sortie :** le backlog contient uniquement des écarts confirmés ou des décisions explicitement ouvertes.

### Phase 2 — Fiabiliser le contact

**Période indicative :** après phase 1  
**Statut :** à planifier

| Initiative | Besoin lié | Résultat attendu | Priorité |
| --- | --- | --- | --- |
| F01 — Valider le succès métier | `success:false`, JSON invalide et HTTP ne doivent pas produire un faux succès | Formulaire non effacé tant que l'acceptation n'est pas confirmée | P1 |
| F02 — Sécuriser l'initialisation | Aucun GET ni donnée dans l'URL | Le contenu reste disponible et un seul gestionnaire de formulaire est actif | P1 |
| F03 — Rendre stockage et file résistants | Aucun message perdu ni déclaration trompeuse | Stockage, saturation, timeout, vidange concurrente et retour en ligne testés | P1 |
| S02 — Encadrer les données personnelles | Transparence et maîtrise locale | Notice, durée, effacement, annulation et destinataire validés | P1 |
| M01 — Synchroniser les sources | Repli, JSON, README et configuration concordants | Profils sociaux génériques retirés; destinataire validé | P2 |

**Jalon de sortie :** les recettes de contact réussissent avec réponses simulées sans envoi réel.

### Phase 3 — Rendre l'expérience accessible

**Période indicative :** à planifier  
**Statut :** à planifier

| Initiative | Besoin lié | Résultat attendu | Priorité |
| --- | --- | --- | --- |
| U01 — Corriger les contrastes | WCAG AA visé | Contraste courant 4,5:1 et composants/grands textes 3:1 mesurés | P1 |
| U02 — Corriger la structure et le clavier | Navigation complète et compréhensible | Repères, h1, lien d'évitement, focus, menu Échap, contrôles nommés | P1 |
| U03 — Respecter mouvement réduit | Aucun mouvement automatique sans consentement utilisateur | Autoplay désactivé, pause disponible, contenu Alpine de repli | P2 |
| S01 — Inventorier les dépendances | Maintenabilité et sécurité | Versions, licences, avis applicables et validation des parcours | P1 |
| S03 — Encadrer les ressources tierces | Résilience et politique de sécurité | CSP/SRI et possibilité d'hébergement vérifiés | P2 |

**Jalon de sortie :** tests clavier, lecteur d'écran, contrastes et mouvement réduits consigné.

### Phase 4 — Valider le contenu DevOps

**Période indicative :** après validation éditoriale du propriétaire  
**Statut :** à valider

| Initiative | Besoin lié | Résultat attendu | Priorité |
| --- | --- | --- | --- |
| Valider public, rôle et proposition de valeur | La page répond à un besoin réel | Décision propriétaire documentée | P1 |
| Qualifier compétences et outils | Éviter les affirmations non étayées | Expérience professionnelle, projet personnel/formation ou apprentissage distingués | P1 |
| Identifier les projets publiables | Fournir des preuves vérifiables | Autorisations obtenues; secrets et données tiers retirés | P1 |
| Réaliser les études de cas | Montrer la contribution | Contexte, rôle, approche, outils, résultats, limites et enseignements publiés | P1 |
| Synchroniser JSON et HTML | Maintenir les modes HTTP et `file://` | Contenu approuvé identique dans les deux sources | P1 |

**Jalon de sortie :** aucune affirmation visible ne dépasse les preuves validées.

### Phase 5 — Optimiser et mieux présenter

**Période indicative :** à planifier  
**Statut :** à planifier

| Initiative | Besoin lié | Résultat attendu | Priorité |
| --- | --- | --- | --- |
| P01 — Optimiser les images | Temps de chargement et stabilité | Réduction visée d'au moins 50 % des octets mesurés en audit | P2 |
| P02 — Mesurer et simplifier le démarrage | Performance reproductible | Trois mesures à froid comparées; scripts et ressources inutiles retirés après validation | P2 |
| U04 — Améliorer confiance, CTA et partage | Comprendre l'offre rapidement | Réalisations autorisées, CTA Contact, métadonnées sociales et titre français validés | P2 |
| SEO — Vérifier canonique, sitemap et robots | Cohérence de publication | Réponses HTTP 200, JSON-LD exact, sitemap soumis si décidé | P2 |

**Jalon de sortie :** mesures documentées, objectifs traités comme des cibles et aucune régression des parcours.

## 6. Dépendances et arbitrages

| Dépendance / risque | Impact | Réponse |
| --- | --- | --- |
| Décision du propriétaire sur public, rôle, compétences et projets | Bloque le repositionnement éditorial | Organiser une validation éditoriale avant toute réécriture publique |
| Conditions du fournisseur Web3Forms | Limite la preuve du succès métier, les quotas et le traitement des données | Vérifier les réponses, restrictions, domaine autorisé et confidentialité |
| GitHub Pages ne permet pas tous les en-têtes | Limite CSP, sécurité et robots au niveau du projet | Tester les possibilités d'hébergement ou du domaine |
| Absence de responsables, capacité et dates | Empêche tout engagement Scrum | Faire valider le propriétaire, les rôles, la cadence et les dates |
| Contenus JSON et HTML maintenus séparément | Risque de divergence | Ajouter la vérification HTTP/`file://` à la définition de fini |

## 7. Suivi de la valeur

| Objectif / initiative | Valeur de départ connue | Cible | Résultat actuel |
| --- | --- | --- | --- |
| Images actives | 1 065 272 octets dans l'audit 2026-10-20 | Réduction initiale visée >= 50 % | À remesurer |
| Performance | Aucun résultat terrain établi | LCP <= 2,5 s, INP <= 200 ms, CLS <= 0,1 au 75e percentile | Objectifs uniquement |
| Contact | Parcours simulé mais pas de validation métier complète | Tous les scénarios F01-F03 validés | À valider |
| Navigation | Six ancres déjà présentes | Ancres, menu, responsive, clavier et zoom validés | À revalider après modifications |

## 8. Gouvernance

- Responsable de la roadmap: à confirmer.
- Product Owner: à confirmer, propriétaire du portefeuille à identifier ou valider.
- Scrum Team: rôles Product, Engineering et Design seulement répertoriés.
- Les changements de phase sont inscrits ici, dans le [Product Backlog](Scrum%20Product%20Backlog.md) et dans [Tasks](../Analyse%20Conception/Tasks.md).
- Une initiative n'est terminée qu'après preuve observable et mise à jour de son identifiant dans la matrice.

## 9. Documents liés

| Document | Utilisation |
| --- | --- |
| [Product Backlog](Scrum%20Product%20Backlog.md) | Élément ordonné des besoins et améliorations |
| [Sprint Backlog](Scrum%20Sprint%20Backlog.md) | Sélection courante, tâches et suivi d'avancement |
| [Matrice des règles](../Analyse%20Conception/Matrice.md) | Règles, statuts, formats et validations |
| [Tasks](../Analyse%20Conception/Tasks.md) | Statut fonctionnel et suivi d'audit |
| [Calendrier Scrum](Calendar.md) | Dates et disponibilité à compléter |

## 10. Historique

| Version | Date | Auteur | Modifications |
| --- | --- | --- | --- |
| 0.1 | 2026-11-18 | Template | Création initiale |
| 1.0 | 2026-11-30 | Copilot | Remplacement du template par les phases PGDigital issues de l'audit, de la matrice et des documents produit |
