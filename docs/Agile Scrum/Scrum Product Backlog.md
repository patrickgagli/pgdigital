---
title: Product Backlog — PGDigital
type: backlog
status: active
created: 2026-11-18
updated: 2026-11-30
tags:
  - agile
  - scrum
  - backlog
---

# Product Backlog — PGDigital

Le backlog ordonne les besoins, défauts et améliorations du portefeuille. Les éléments sont détaillés ici; leur exécution est suivie dans le [Sprint Backlog](Scrum%20Sprint%20Backlog.md).

## 1. Objectif produit

Présenter un profil DevOps crédible et vérifiable, permettre une prise de contact compréhensible et conserver une publication statique simple sur GitHub Pages.

**Documents de référence :**

- [PRD](../Analyse%20Conception/PRD.md)
- [Cahier des charges](../Analyse%20Conception/Cahier%20des%20charges.md)
- [Matrice des règles](../Analyse%20Conception/Matrice.md)
- [Tasks](../Analyse%20Conception/Tasks.md)
- [Roadmap](Roadmap.md)

## 2. Conventions

### Types

| Type | Utilisation |
| --- | --- |
| User story | Besoin du visiteur ou du mainteneur |
| Story technique | Travail nécessaire à la fiabilité, sécurité ou maintenabilité |
| Bug | Comportement constaté qui ne respecte pas la règle attendue |
| Défaut | Écart de qualité déjà identifié dans l'audit |
| Décision | Choix produit ou éditorial à faire confirmer |

### États

| État | Signification |
| --- | --- |
| À valider | Besoin ou preuve à faire confirmer |
| Créé | Élément enregistré |
| Accepté | Périmètre compris |
| Estimé | Effort estimé |
| Planifié | Sélectionné pour un sprint |
| En cours | Travail commencé |
| Fini | Critères d'acceptation satisfaits; définition de fini respectée |

### Priorités

- P1: fiabilité, confidentialité, données, accessibilité structurante ou blocage produit.
- P2: maintenabilité, résilience, performance et amélioration UX importante.
- P3: amélioration secondaire ou visibilité une fois les preuves disponibles.

Les estimations sont à produire avec l'équipe; aucune capacité n'est connue à ce jour.

## 3. Vue d'ensemble

| ID | Nom | Type | Epic | Priorité | Estimation | État |
| --- | --- | --- | --- | --- | --- | --- |
| DEC-01 | Valider le positionnement DevOps | Décision | Contenu DevOps | P1 | À estimer | À valider |
| DEC-02 | Valider les compétences et projets publiables | Décision | Contenu DevOps | P1 | À estimer | À valider |
| DEF-01 | Traiter explicitement le succès métier du contact | Défaut | Fiabilité du contact | P1 | À estimer | Créé |
| DEF-02 | Sécuriser l'initialisation du formulaire | Défaut | Fiabilité du contact | P1 | À estimer | Créé |
| DEF-03 | Fiabiliser brouillon, file et stockage | Défaut | Fiabilité du contact | P1 | À estimer | Créé |
| DEF-04 | Encadrer les données personnelles du contact | Défaut | Confidentialité | P1 | À estimer | À valider |
| DEF-05 | Synchroniser HTML de repli, JSON et configuration | Défaut | Cohérence du site | P2 | À estimer | Créé |
| DEF-06 | Corriger les contrastes | Défaut | Accessibilité | P1 | À estimer | Créé |
| US-01 | Naviguer au clavier sur toute la page | User story | Accessibilité | P1 | À estimer | Créé |
| US-02 | Respecter la préférence de mouvement réduit | User story | Accessibilité | P2 | À estimer | Créé |
| TS-01 | Inventorier et mettre à niveau les dépendances | Story technique | Maintenabilité | P1 | À estimer | Créé |
| TS-02 | Encadrer les ressources tierces et CSP | Story technique | Sécurité | P2 | À estimer | Créé |
| DEF-07 | Réduire les images actives | Défaut | Performance | P2 | À estimer | Créé |
| TS-03 | Mesurer et simplifier le démarrage | Story technique | Performance | P2 | À estimer | Créé |
| US-03 | Comprendre rapidement l'offre DevOps | User story | Conversion | P2 | À estimer | À valider |
| TS-04 | Finaliser les métadonnées sociales et SEO | Story technique | Visibilité | P2 | À estimer | Créé |
| DEC-03 | Décider du consentement aux cookies | Décision | Conformité produit | P2 | À estimer | À valider |
| US-04 | Maintenir le contenu via JSON et repli | User story | Maintenabilité du contenu | P2 | À estimer | Créé |

## 4. Éléments détaillés

### DEC-01 — Valider le positionnement DevOps

| Champ | Valeur |
| --- | --- |
| Type | Décision |
| État | À valider |
| Epic | Contenu DevOps |
| Priorité | P1 |
| Source | [PRD](../Analyse%20Conception/PRD.md), [Matrice MR-35](../Analyse%20Conception/Matrice.md) |
| Dépendances | Aucun travail éditorial visible ne doit précéder cette décision |

**Décision attendue :** public prioritaire, rôle visé, domaines proposés, niveau de preuve attendu et usage des notions professionnelle/personnelle/apprentissage.

**Critères d'acceptation :**

- Le propriétaire approuve par écrit les énoncés retenus.
- Aucun vocabulaire n'induit une maîtrise ou une mission non confirmée.
- La décision est répercutée dans le PRD, le JSON et le HTML de repli.

### DEC-02 — Valider les compétences et projets publiables

| Champ | Valeur |
| --- | --- |
| Type | Décision |
| État | À valider |
| Epic | Contenu DevOps |
| Priorité | P1 |
| Source | MR-35 à MR-38 |
| Dépendances | DEC-01 |

**Description :** identifier les compétences prouvées, les outils réellement utilisés, les projets autorisés et les résultats publiables.

**Critères d'acceptation :**

- Chaque compétence possède une classification et une preuve ou limite.
- Chaque projet possède une autorisation, un rôle personnel et des détails anonymisés si nécessaire.
- Aucun secret, identifiant, donnée client ou détail opérationnel non autorisé n'est publié.

### DEF-01 — Traiter explicitement le succès métier du contact

| Champ | Valeur |
| --- | --- |
| Type | Défaut |
| État | Créé |
| Epic | Fiabilité du contact |
| Priorité | P1 |
| Source | Audit F01; [Matrice MR-18](../Analyse%20Conception/Matrice.md) |

**Critères d'acceptation :**

- HTTP 200 avec `success:false` n'affiche aucun succès.
- JSON invalide ou réponse mal formée est rejetée comme échouée.
- Le formulaire et le brouillon ne sont effacés qu'après succès métier conforme.
- Les libellés ne promettent pas la livraison finale.

### DEF-02 — Sécuriser l'initialisation du formulaire

| Champ | Valeur |
| --- | --- |
| Type | Défaut |
| État | Créé |
| Epic | Fiabilité du contact |
| Priorité | P1 |
| Source | Audit F02 |

**Critères d'acceptation :**

- Aucun formulaire natif ne peut soumettre des données dans l'URL.
- Un JSON lent, absent ou invalide ne masque pas le contenu ni le moyen de contact de repli.
- Un seul gestionnaire de soumission reste actif.
- Le bouton reste utilisable après timeout ou erreur.

### DEF-03 — Fiabiliser brouillon, file et stockage

| Champ | Valeur |
| --- | --- |
| Type | Défaut |
| État | Créé |
| Epic | Fiabilité du contact |
| Priorité | P1 |
| Source | Audit F03 |

**Critères d'acceptation :**

- Le stockage interdit ou saturé est signalé sans faux message sauvegardé.
- Les réponses 400/429/503 et les timeouts ne produisent ni doublon ni perte silencieuse.
- Les vidanges sont sérialisées et empêchent les conflits entre onglets.
- Une file pleine affiche une conséquence compréhensible.

### DEF-04 — Encadrer les données personnelles du contact

| Champ | Valeur |
| --- | --- |
| Type | Défaut |
| État | À valider |
| Epic | Confidentialité |
| Priorité | P1 |
| Source | Audit S02; [Matrice MR-23](../Analyse%20Conception/Matrice.md) |

**Critères d'acceptation :**

- Responsable, finalité, destinataire, conservation, droits et base juridique à valider sont décrits près du formulaire.
- Brouillon et file peuvent être effacés ou annulés selon la décision retenue.
- Aucun brouillon expiré n'est restauré.
- Les conditions du fournisseur sont vérifiées sans sollicitation abusive de la production.

### DEF-05 — Synchroniser HTML de repli, JSON et configuration

| Champ | Valeur |
| --- | --- |
| Type | Défaut |
| État | Créé |
| Epic | Cohérence du site |
| Priorité | P2 |
| Source | Audit M01 |

**Critères d'acceptation :**

- Le nom, le destinataire, l'adresse et les réseaux visibles sont cohérents en HTTP et `file://`.
- Les liens sociaux génériques sont retirés jusqu'à validation.
- La configuration réelle est conforme au README et à la documentation associée.
- Le mode consentement n'est décrit comme actif qu'après intégration réelle.

### DEF-06 — Corriger les contrastes

| Champ | Valeur |
| --- | --- |
| Type | Défaut |
| État | Créé |
| Epic | Accessibilité |
| Priorité | P1 |
| Source | Audit U01 |

**Critères d'acceptation :**

- Texte courant >= 4,5:1.
- Grand texte et composants graphiques concernés >= 3:1.
- Navigation, placeholders, formulaires, états focus/erreur/désactivé sont vérifiés dans les deux thèmes.

### US-01 — Naviguer au clavier sur toute la page

**User story :** En tant que visiteur utilisant le clavier ou un lecteur d'écran, je veux comprendre les sections et contrôler les actions afin d'accéder à tout le contenu sans piège ni survol obligatoire.

| Champ | Valeur |
| --- | --- |
| Type | User story |
| État | Créé |
| Epic | Accessibilité |
| Priorité | P1 |
| Source | Audit U02 |

**Critères d'acceptation :**

- Ajouter repère `main`, `h1`, titres hiérarchisés et lien d'évitement.
- Nommer les contrôles Owl; rendre les descriptions disponibles sans survol.
- Fermer le menu avec Échap, restituer le focus et synchroniser le libellé.
- Parcours clavier, zoom 200 % et lecteur d'écran validés.

### US-02 — Respecter la préférence de mouvement réduit

**User story :** En tant que visiteur sensible au mouvement, je veux consulter les contenus sans autoplay ni animation non contrôlée.

| Champ | Valeur |
| --- | --- |
| Type | User story |
| État | Créé |
| Epic | Accessibilité |
| Priorité | P2 |
| Source | Audit U03 |

**Critères d'acceptation :**

- Désactiver l'autoplay sous `prefers-reduced-motion: reduce`.
- Permettre la pause des animations automatiques.
- Afficher le titre complet et le contenu utile si Alpine échoue ou est désactivé.

### TS-01 — Inventorier et mettre à niveau les dépendances

| Champ | Valeur |
| --- | --- |
| Type | Story technique |
| État | Créé |
| Epic | Maintenabilité |
| Priorité | P1 |
| Source | Audit S01 |

**Critères d'acceptation :**

- Versions, licences et empreintes vérifiables sont consignées.
- Aucun doublon jQuery ou autre bibliothèque n'est chargé.
- Les avis applicables sont examinés; les fichiers vendus ne sont pas modifiés manuellement.
- Navigation, responsive, carrousels et contact sont retestés.

### TS-02 — Encadrer les ressources tierces et CSP

| Champ | Valeur |
| --- | --- |
| Type | Story technique |
| État | Créé |
| Epic | Sécurité |
| Priorité | P2 |
| Source | Audit S03 |

**Critères d'acceptation :**

- Alpine est figé ou remplacé localement.
- Les ressources tierces sont locales ou protégées par les mécanismes compatibles.
- La politique CSP possible est testée sans droits excessifs.
- Les limites de GitHub Pages sont documentées.

### DEF-07 — Réduire les images actives

| Champ | Valeur |
| --- | --- |
| Type | Défaut |
| État | Créé |
| Epic | Performance |
| Priorité | P2 |
| Source | Audit P01 |

**Critères d'acceptation :**

- Définir dimensions affichées, format optimal, `width`/`height` ou ratio stable.
- Appliquer les images HTML et JSON sans 404.
- Mesurer une réduction; la cible initiale est >= 50 % des 1 065 272 octets.
- Aucun décalage notable ou dégradation anormale à densité élevée.

### TS-03 — Mesurer et simplifier le démarrage

| Champ | Valeur |
| --- | --- |
| Type | Story technique |
| État | Créé |
| Epic | Performance |
| Priorité | P2 |
| Source | Audit P02 |

**Critères d'acceptation :**

- Produire au moins trois mesures par profil réseau avant/après.
- Distinguer cache chaud et premier chargement.
- Retirer uniquement les ressources dont l'utilité est vérifiée.
- Suivre LCP, INP et CLS sans les présenter comme des résultats acquis.

### US-03 — Comprendre rapidement l'offre DevOps

**User story :** En tant que recruteur ou responsable technique, je veux comprendre le rôle, les preuves et l'action suivante afin d'évaluer rapidement l'offre.

| Champ | Valeur |
| --- | --- |
| Type | User story |
| État | À valider |
| Epic | Conversion |
| Priorité | P2 |
| Source | Audit U04 |
| Dépendances | DEC-01, DEC-02 |

**Critères d'acceptation :**

- Le rôle, la valeur apportée et les prochaines actions sont compréhensibles dès le premier écran.
- Les réalisations sont réelles, autorisées et vérifiables.
- Un appel à l'action mène à la section Contact.

### TS-04 — Finaliser les métadonnées sociales et SEO

| Champ | Valeur |
| --- | --- |
| Type | Story technique |
| État | Créé |
| Epic | Visibilité |
| Priorité | P2 |
| Source | Audit U04 |

**Critères d'acceptation :**

- Titre, description, canonique et données structurées sont cohérents.
- Open Graph, Twitter Card et image locale ne sont ajoutés qu'après décision.
- Le sitemap est soumis si décidé; les limites du `robots.txt` du sous-domaine sont documentées.

### DEC-03 — Décider du consentement aux cookies

| Champ | Valeur |
| --- | --- |
| Type | Décision |
| État | À valider |
| Epic | Conformité produit |
| Priorité | P2 |
| Source | [Matrice MR-31](../Analyse%20Conception/Matrice.md) |

**Critères d'acceptation :**

- Besoin, texte, préférences, bandeau et API sont décidés ensemble.
- Tant que le service n'est pas intégré, les fichiers de consentement restent hors du parcours actif.

### US-04 — Maintenir le contenu via JSON et repli

**User story :** En tant que mainteneur, je veux modifier une donnée unique cohérente afin de préserver les rendus HTTP et statique.

| Champ | Valeur |
| --- | --- |
| Type | User story |
| État | Créé |
| Epic | Maintenabilité du contenu |
| Priorité | P2 |

**Critères d'acceptation :**

- Toute donnée visible pilotée est synchronisée dans `json/site-data.json` et `index.html`.
- Les chemins locaux existent.
- Les URL externes passent les règles HTTP(S)/mailto.
- HTTP et `file://` sont vérifiés.

## 5. Affinage

- Cadence: à définir avec le Scrum Team.
- Responsable de l'ordre: Product Owner à confirmer.
- Découper les éléments après validation des dépendances, preuves et critères.
- Toute nouvelle donnée ou règle doit être ajoutée à la [Matrice](../Analyse%20Conception/Matrice.md).

## 6. Définition de fini

- [ ] Critères d'acceptation satisfaits.
- [ ] Validation JavaScript et HTML applicable effectuée.
- [ ] Recette HTTP et `file://` effectuée pour les changements de contenu ou chargement.
- [ ] Six ancres, menu, carrousels et responsive vérifiés si l'exécution peut les affecter.
- [ ] Formulaire testé avec réponses simulées sans envoi réel.
- [ ] Documentation, matrice et Tasks actualisés.
- [ ] README mis à jour si une fonctionnalité publique ou une limitation change.

## 7. Historique

| Date | Auteur | Modification |
| --- | --- | --- |
| 2026-11-18 | Template | Création initiale |
| 2026-11-30 | Copilot | Remplacement du template par les éléments issus de la matrice et du suivi d'audit |
