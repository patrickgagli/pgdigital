# Matrice des règles, statuts, formats, validations et liens métier

## 1. Identification

| Information | Valeur |
| --- | --- |
| Produit | PGDigital - portfolio statique |
| Date de mise à jour | 2026-11-30 |
| Version | 1.0 |
| Portée | Règles observées dans le code, exigences documentées, états livrés et éléments restant à valider |
| Références principales | [PRD](PRD.md), [Cahier des charges](Cahier%20des%20charges.md), [Analyse des besoins](Analyse%20des%20besoins.md), [Architecture](Architecture.md), [Modélisation](Modélisation.md), [UX-UI](UX-UI.md), [Tasks](Tasks.md) |

## 2. Statuts normalisés

| Statut | Définition |
| --- | --- |
| Livré | Présent dans l'état actuel du code et identifié dans le suivi comme implémenté. |
| Partiel | Un comportement existe, mais sa validation, sa robustesse ou sa documentation reste incomplète. |
| À valider | Implémentation ou recette existante, mais décision métier, preuve ou validation finale manquante. |
| À faire | Travaux non encore réalisés ou non intégrés au parcours principal. |
| À confirmer | Information, propriétaire, règle ou approbation inconnue dans les documents disponibles. |
| Non intégré | Fichiers ou fonctionnalités présents dans le dépôt, mais absent du chargement ou du parcours actif. |

Une mention « livrée » décrit la présence du code; elle ne vaut ni certification, ni conformité totale, ni validation production.

## 3. Matrice principale

| ID | Domaine | Règle ou état métier | Format attendu | Statut | Validation / recette | Source ou lien |
| --- | --- | --- | --- | --- | --- | --- |
| MR-01 | Produit | PGDigital est une page unique en français, publiée sous forme de fichiers statiques. Le positionnement DevOps est une cible, pas une preuve d'expérience. | HTML, CSS, JavaScript, JSON; langue `fr`. | Livré / à valider | Ouvrir directement `index.html`; vérifier la cible éditoriale avec le propriétaire. | [PRD](PRD.md), [Cahier des charges](Cahier%20des%20charges.md) |
| MR-02 | Navigation | Présenter les six sections Accueil, À propos, Services, Compétences, Outils et Contact. | Ancres `slide01` à `slide06`, une section par ancre. | Livré | Cliquer ou charger chaque ancre; vérifier la correspondance avec la section et la navigation active. | [Modélisation](Modélisation.md), [Cahier des charges](Cahier%20des%20charges.md) |
| MR-03 | Navigation | Synchroniser chaque `data-section`, `data-menuanchor`, lien `href` et entrée du tableau `anchors` fullPage.js. | Chaque ancre apparaît exactement dans les quatre emplacements concernés. | Livré | Rechercher les six ancres dans `index.html` et `js/custom.js`; tester 1440 × 900, 390 × 844 et 320 px. | [Tasks](Tasks.md), `../../index.html`, `../../js/custom.js` |
| MR-04 | Navigation | Utiliser fullPage.js sur grand écran et le défilement normal sous 768 px de largeur. | `responsiveWidth: 768`; mode responsive compatible avec la hauteur du header. | Livré / à valider | Vérifier l'activation sous 768 px et l'absence de recouvrement du header. | [Cahier des charges](Cahier%20des%20charges.md), `../../js/custom.js` |
| MR-05 | Navigation | Le menu mobile peut s'ouvrir, se fermer et annoncer son état. | Bouton natif; `aria-expanded` vaut `true` ou `false`; fermeture après sélection ou Échap cible à corriger. | Livré partiellement | Vérifier ouverture, fermeture, sélection de lien et `aria-expanded` à 390 × 844; test clavier complet à prévoir. | [UX-UI](UX-UI.md), [Tasks](Tasks.md) |
| MR-06 | Contenu JSON | Les faits, services, compétences, outils, contacts et profils sociaux proviennent de `json/site-data.json` en HTTP. | JSON valide; tableaux `facts`, `services`, `skills`, `tools`; objet `contact`; tableau `social`. | Livré | Servir le dépôt via HTTP; vérifier chaque conteneur rendu et l'absence d'erreur console. | [Modélisation](Modélisation.md), `../../json/site-data.json`, `../../js/data.js` |
| MR-07 | Contenu JSON | Conserver dans `index.html` un repli statique utile pour les JSON indisponibles ou une ouverture directe en `file://`. | Texte et liens HTML présents; six sections navigables. | Livré / à valider | Tester HTTP, `file://`, JSON lent, absent ou invalide et CDN indisponible. | [Architecture](Architecture.md), `../../index.html` |
| MR-08 | Contenu | Toute modification du contenu piloté doit être reproduite dans le JSON et le HTML de repli. | Les textes, valeurs, images, liens sociaux et coordonnées restent cohérents dans les deux sources. | À faire comme contrôle récurrent | Comparer les valeurs visibles avec `json/site-data.json` et `index.html`; supprimer les liens sociaux génériques jusqu'à validation. | [Tasks](Tasks.md), [Modélisation](Modélisation.md) |
| MR-09 | Sécurité du rendu | Insérer les textes JSON avec `textContent`, jamais comme HTML interprété. | Chaînes de caractères; aucun HTML injecté. | Livré | Revue de `js/data.js`; test avec chaînes contenant des balises ou du JavaScript. | [Architecture](Architecture.md), `../../js/data.js` |
| MR-10 | Sécurité des liens | Les URL dynamiques n'acceptent que les schémas `http`, `https` ou `mailto`. | URL absolue ou relative sûre selon le contexte; URL invalide ignorée. | Livré | Tester une URL vide, `javascript:`, `https://` et `mailto:`. | [Architecture](Architecture.md), [Modélisation](Modélisation.md) |
| MR-11 | Images | Toute nouvelle ressource locale doit exister sous `img/` ou dans le dossier ciblé. | Chemin relatif local; texte alternatif utile ou décoratif selon le contexte. | Livré / à valider | Vérifier les cibles `src`, les erreurs réseau et les attributs `alt`. | [Structure](Structure.md), [UX-UI](UX-UI.md) |
| MR-12 | Carrousels | Faits, Services, Compétences et Outils disposent d'un Owl Carousel adapté aux dimensions. | 1 à 3 éléments selon les breakpoints; navigation, points et recalcul configurés. | Livré | Vérifier les quatre groupes, le recalcul, les contrôles nommés et les clones éventuels. | [Cahier des charges](Cahier%20des%20charges.md), `../../js/custom.js` |
| MR-13 | Animation | Les animations sont déclenchées selon la visibilité et respectent les préférences système lorsque corrigées. | Classe `animate` puis classe Animate.css; pause ou désactivation avec `prefers-reduced-motion`. | Livré partiellement | Vérifier animation normale, mouvement réduit, chargement d'Alpine défaillant et visibilité des contenus. | [UX-UI](UX-UI.md), [Tasks](Tasks.md) |
| MR-14 | Thème | Proposer les thèmes clair et sombre avec préférence persistante. | Valeur `dark-mode` dans `localStorage`: `dark` ou `light`; attribut `data-bs-theme`; `aria-pressed` cohérent. | Livré | Basculer plusieurs fois; recharger; vérifier les deux thèmes et le libellé accessible. | [Architecture](Architecture.md), `../../js/scripts.js` |
| MR-15 | Contact | Les champs nom, prénom, email et message sont obligatoires; l'email utilise le format HTML natif. | Type `text` ou `email`; attribut `required`; attributs `autocomplete` appropriés. | Livré | Soumettre vide, email invalide et email valide; vérifier que la soumission est bloquée puis autorisée. | [Cahier des charges](Cahier%20des%20charges.md), `../../index.html` |
| MR-16 | Contact | Le formulaire annonce les états dans `#form-messages` avec `role=status` et `aria-live=polite`. | Texte français; erreur ou succès sans ambiguïté; bouton désactivé pendant l'envoi distant. | Livré partiellement | Intercepter les réponses positives, rejet, réseau en échec et timeout; vérifier que le bouton est réactivé. | [UX-UI](UX-UI.md), `../../js/custom.js` |
| MR-17 | Contact | Envoyer uniquement un POST JSON à l'endpoint configuré si `endpoint` et `accessKey` sont présents. | Requête JSON avec `Content-Type: application/json`; payload contenant les coordonnées, le message et les métadonnées prévues. | Livré / à valider | Simuler 200 positif, `success:false`, JSON invalide, 400, 429, 503 et timeout sans envoi réel. | [Modélisation](Modélisation.md), `../../json/contact-form.json` |
| MR-18 | Succès métier du contact | N'annoncer le succès et ne pas effacer le formulaire qu'après confirmation explicite du succès métier du fournisseur. | Réponse JSON avec indicateur positif conforme au fournisseur; HTTP seul insuffisant. | À faire | Tester les réponses positives, négatives, mal formées et HTTP non 2xx. | [Tasks](Tasks.md), constat F01 |
| MR-19 | Repli contact | Si la configuration distante manque, utiliser un lien `mailto:` prérempli sans prétendre que l'envoi est réalisé. | Objet et corps encodés; destinataire configuré; message exact indiquant l'ouverture du client de messagerie. | Livré / à valider | Désactiver la configuration; vérifier sujet, corps, destinataire et statut visible. | [Cahier des charges](Cahier%20des%20charges.md), `../../js/custom.js` |
| MR-20 | Anti-spam | Conserver le champ piège `company`; sa présence côté client ne remplace pas une protection serveur. | Champ caché; soumission silencieuse de la page si rempli par un robot. | Livré / limites à confirmer | Tester la soumission normale et la soumission avec le champ piège; ne pas présenter cela comme une protection serveur complète. | [Architecture](Architecture.md), `../../index.html` |
| MR-21 | Brouillon | Conserver les saisies non soumises dans `localStorage` sous `pgdigital:contact:draft`. | Objet JSON avec `last_name`, `first_name`, `email`, `message`; conservation uniquement tant que une règle métier n'est pas décidée. | Livré / à valider | Vérifier restauration, saisie, effacement après succès sûr, stockage interdit et saturation. | [Modélisation](Modélisation.md), `../../js/custom.js` |
| MR-22 | File locale | Conserver les envois échoués dans `pgdigital:contact:outbox`, limité par `maxQueued`, puis réémettre au chargement et sur `online`. | Tableau JSON de payloads; longueur maximale issue de la configuration. | Livré partiellement | Simuler 503 puis 200, retour en ligne, file pleine, vidanges concurrentes et enregistrement impossible. | [Tasks](Tasks.md), constat F03 |
| MR-23 | Confidentialité contact | Définir avant validation le responsable, la finalité, la conservation, les destinataires, les droits, l'effacement et l'annulation de la file. | Notice lisible près du formulaire; durée, base légale et destinataire validés. | À faire | Relecture du propriétaire ou du responsable compétent; tests d'effacement, expiration et annulation. | [UX-UI](UX-UI.md), [Tasks](Tasks.md), constat S02 |
| MR-24 | Configuration publique | La clé d'accès du formulaire est une donnée publique côté client, jamais un secret serveur ou une valeur à documenter. | Endpoint HTTPS et clé éventuellement configurée dans `json/contact-form.json`. | Livré / à confirmer | Vérifier les restrictions, termes, quotas et domaines du fournisseur sans divulguer la clé dans les documents. | [Architecture](Architecture.md), `../../json/contact-form.json` |
| MR-25 | Responsive | Éviter débordement horizontal, titre tronqué et chevauchement dans le Contact et le pied de page. | 390 × 844 et 320 × 568 sans chevauchement; footer normal sous 768 px ou 600 px de hauteur. | Livré / à revalider | Tests navigateur aux dimensions indiquées et lors du zoom 200 %. | [Cahier des charges](Cahier%20des%20charges.md), [Tasks](Tasks.md) |
| MR-26 | Accessibilité | Utiliser des textes alternatifs utiles, des libellés explicites, des états ARIA et une structure visible au clavier. | `alt`, `aria-label`, `aria-expanded`, `aria-pressed`, association des champs, repère `main`, `h1` et lien d'évitement. | Partiel / à faire | Parcours clavier, zoom 200 %, lecteur d'écran, contraste des thèmes, focus et états. | [UX-UI](UX-UI.md), [Tasks](Tasks.md) |
| MR-27 | Contrastes | Viser 4,5:1 pour le texte courant et 3:1 pour les grands textes et composants graphiques concernés. | WCAG AA ciblée, sans déclaration de conformité certifiée. | À faire | Mesurer les états clair, sombre, focus, erreur, désactivé et les placeholders. | [UX-UI](UX-UI.md), constat U01 |
| MR-28 | Mouvement | Respecter `prefers-reduced-motion`, permettre la pause et suspendre les animations automatiques au focus ou au survol. | Préférence CSS système; contrôles de pause; texte complet disponible. | À faire | Tester avec mouvement réduit activé et désactivé; vérifier les carrousels, compteurs, transitions et texte Alpine. | [UX-UI](UX-UI.md), constat U03 |
| MR-29 | Dépendances | Ne pas modifier les bibliothèques vendues ni charger plusieurs versions d'une même bibliothèque. | Fichiers locaux conservés; CDN fignés ou remplacés selon l'audit. | Livré partiellement | Inventaire des versions, utilisation réelle, licences, alertes applicables et validation des parcours. | [Structure](Structure.md), constat S01 |
| MR-30 | CDN tiers | Alpine.js, Bootstrap Icons, Raleway et les services externes doivent être encadrés par une politique de disponibilité et de sécurité. | Version Alpine figée idéalement; SRI/CSP locaux ou hébergement local selon faisabilité. | À faire | Désactiver les CDN; tester la page hors ligne; vérifier CSP, SRI, `crossorigin` et violations. | [Architecture](Architecture.md), constat S03 |
| MR-31 | Consentement aux cookies | Ne pas présenter le consentement comme intégré tant que le bandeau HTML et l'API serveur ne sont pas ajoutés. | `js/cookie_consent.js` et `css/cookie_consent.css` absents du chargement actif; API compatible à définir. | Non intégré | Décision produit puis ajout explicite du bandeau, des préférences et de l'API. | [Tasks](Tasks.md), [Architecture](Architecture.md) |
| MR-32 | Référencement | Conserver la langue, le titre, la description, l'auteur, la canonique, les métadonnées visibles et les données structurées exactes. | URL canonique `https://patrickgagli.github.io/pgdigital/`; JSON-LD `Person`, `WebSite`, `WebPage`; sitemap sans fragments. | Livré / à valider | Inspecter `index.html`, `sitemap.xml` et `robots.txt`; tester les réponses HTTP 200. | [Architecture](Architecture.md), `../../README.md` |
| MR-33 | Référencement | Ne pas annoncer l'indexation automatique grâce à `robots.txt` sur ce sous-domaine GitHub Pages. | Publication racine sur `patrickgagli.github.io` ou domaine personnalisé nécessaire. | À confirmer / à faire | Vérifier les règles à la racine du domaine et soumettre le sitemap séparément à Google Search Console. | [Architecture](Architecture.md), `../../robots.txt` |
| MR-34 | Partage social | Open Graph et Twitter Card restent à ajouter si retenus; aucune promesse ne doit être faite avant livraison. | Métadonnées françaises avec titre, description, URL canonique et image locale. | À faire | Inspecter les balises après implémentation et tester le rendu d'aperçu sur les plateformes retenues. | [Cahier des charges](Cahier%20des%20charges.md), [Tasks](Tasks.md) |
| MR-35 | Contenu éditorial DevOps | Toute compétence, expérience, service ou projet publié doit être validé par le propriétaire. | Énoncé factuel, catégorie, preuves, autorisations et distinction entre expérience professionnelle, projet personnel/formation et apprentissage. | À confirmer / à faire | Revue éditoriale; inventaire des preuves; validation écrite du propriétaire. | [PRD](PRD.md), [Modélisation](Modélisation.md) |
| MR-36 | Étude de cas cible | Publier une étude de cas uniquement avec contexte, contribution personnelle, approche, outils réels, résultats vérifiables, limites et enseignements. | Entités cibles `id`, `title`, `context`, `personalContribution`, `approach`, `tools`, `results`, `limitations`, `learnings`, `authorizationStatus`. | À faire | Revoir les preuves et autorisations; vérifier la sortie dans la mise en page accessible et mobile. | [Modélisation](Modélisation.md), [UX-UI](UX-UI.md) |
| MR-37 | Confidentialité publique | Aucun secret, identifiant, donnée client ou détail opérationnel non autorisé ne peut apparaître dans une étude de cas ou une page publique. | Contenu anonymisé ou expurgé; autorisation enregistrée. | À faire | Revue propriétaire avant publication et revue des fichiers livrés. | [Cahier des charges](Cahier%20des%20charges.md), [UX-UI](UX-UI.md) |
| MR-38 | Profils sociaux | Ne rendre que des liens sociaux réels et approuvés. | Objet `social` avec `label`, `icon`, `url`; URL HTTP(S) valide. | À faire pour le HTML statique | Le tableau JSON est actuellement vide; retirer les liens génériques du repli HTML jusqu'à leur fourniture. | [Modélisation](Modélisation.md), [Tasks](Tasks.md), constat M01 |
| MR-39 | Documentation | Toute modification fonctionnelle doit être répercutée dans les documents techniques, la structure, les tâches et le README concernés. | Même modification: code, documentation liée, suivi d'état et limitations publiques. | Livré comme règle | Vérifier les fichiers modifiés avant livraison et actualiser les statuts selon l'état réel. | [Tasks](Tasks.md), [Structure](Structure.md) |

## 4. Formats des données

### 4.1 Contenu JSON

```json
{
  "facts": [
    { "icon": "bi-*", "value": 0, "label": "Texte" }
  ],
  "services": [
    { "icon": "bi-*", "title": "Texte", "description": "Texte" }
  ],
  "skills": [
    { "name": "Texte", "image": "img/...", "description": "Texte" }
  ],
  "tools": [
    { "name": "Texte", "image": "img/...", "description": "Texte" }
  ],
  "contact": {
    "name": "Texte",
    "address": "Texte",
    "email": "adresse@example.com"
  },
  "social": [
    { "label": "Texte", "icon": "bi-*", "url": "https://..." }
  ]
}
```

- Les textes sont insérés comme texte; ne pas fournir de HTML attendu comme rendu enrichi.
- Les chemins d'images sont relatifs à la racine du dépôt.
- Les URLs sociales doivent être approuvées et commencer par `http://` ou `https://`.
- Le modèle est partiel par rapport à la cible DevOps: les champs qualifiés et les études de cas ne sont pas encore définis dans `site-data.json`.

### 4.2 Configuration du formulaire

```json
{
  "endpoint": "https://...",
  "accessKey": "Valeur publique; ne pas recopier dans la documentation",
  "recipient": "adresse@example.com",
  "subjectPrefix": "Préfixe",
  "storage": {
    "draftKey": "pgdigital:contact:draft",
    "outboxKey": "pgdigital:contact:outbox",
    "maxQueued": 10
  },
  "messages": {}
}
```

- `endpoint` et `accessKey` doivent être présents ensemble pour activer l'envoi distant.
- Les clés de stockage et les messages sont configurables, mais les clés locales actuelles doivent rester synchronisées avec le code.
- Ne pas placer de secret serveur dans ce fichier.

### 4.3 Payload de contact

| Champ | Format | Obligatoire |
| --- | --- | --- |
| `access_key` | Chaîne publique | Oui si l'envoi distant est configuré |
| `subject` | Préfixe + prénom + nom | Oui |
| `from_name` | Prénom + nom | Oui |
| `name` | Prénom + nom | Oui |
| `email` | Adresse email valide | Oui |
| `message` | Texte brut non vide | Oui |
| `savedAt` | ISO 8601 | Oui lors de la construction actuelle |

Le champ piège `company` ne fait pas partie du payload JSON fonctionnel.

## 5. Matrice des statuts ouverts prioritaires

| Priorité | Identifiant | État actuel | Point d'entrée de validation |
| --- | --- | --- | --- |
| P1 | F01 | À faire | Réponses Web3Forms positives, négatives et mal formées |
| P1 | F02 | À faire | JSON lent/absent/invalide, scripts bloqués, préchargeur, accès direct |
| P1 | F03 | À faire | Stockage plein/interdit, 400/429/503, timeout, file pleine, retour en ligne |
| P1 | S02 | À faire | Notice, conservation, effacement, annulation et droits |
| P1 | S01 | À faire | Inventaire et mise à niveau des dépendances |
| P1 | U01 | À faire | Contraste AA dans les deux thèmes |
| P1 | U02 | À faire | Structure, clavier, lecteur d'écran, menu et cible 44 × 44 |
| P1 | U03 | À faire | Mouvement réduit et mécanismes de pause |
| P1 | P01 | À faire | Poids des images, formats, dimensions et déplacement de mise en page |
| P1 | P02 | À faire | LCP, INP, CLS, scripts inutiles, préchargeur et cache |
| P2 | M01 | À faire | Repli HTML, liens sociaux, JSON, README et configuration |
| P2 | S03 | À faire | Ressources tierces, CSP, SRI et en-têtes |
| P2 | U04 | À faire | Contenu validé, CTA, métadonnées sociales et partage |

Les identifiants ci-dessus proviennent du suivi d'audit de [Tasks](Tasks.md). Ils ne sont pas des classifications CVSS ni une preuve de vulnérabilité exploitable.

## 6. Validations communes

### 6.1 Validation automatique disponible

```powershell
node --check js/custom.js
node --check js/data.js
node --check js/scripts.js
node --check js/cookie_consent.js
npx --yes html-validate@latest index.html
```

### 6.2 Recette navigateur minimale

- Absence d'erreurs console ou de ressources locales introuvables.
- Les six ancres conduisent à leurs sections.
- Le menu mobile ouvre, ferme et synchronise `aria-expanded`.
- Les carrousels, icônes, Alpine.js et thème sombre fonctionnent.
- Le formulaire valide les champs requis et l'email.
- Le repli `mailto:` contient le sujet et le message préremplis.
- HTTP affiche les données JSON; `file://` conserve le repli HTML.
- Les vues 390 × 844, 320 × 568, 1440 × 900 et le zoom 200 % ne présentent ni débordement ni chevauchement.

### 6.3 Recette du formulaire

Effectuer les tests avec des réponses simulées ou une instance de test. Ne pas envoyer de message réel sans accord.

- Réponse positive conforme: succès métier confirmé, puis réinitialisation uniquement après validation.
- `success:false`: échec explicite, conservation du message.
- JSON invalide ou 2xx sans réponse attendue: pas de faux succès.
- HTTP 400, 429, 503 et timeout: état explicite, file ou repli conforme.
- Stockage interdit ou plein: aucune affirmation trompeuse de sauvegarde.
- Retour en ligne: une seule vidange sérialisée par les onglets.
- Nouvelle saisie pendant une vidange: aucune écriture ou suppression concurrente non maîtrisée.

## 7. Liens métier à maintenir

| Sujet | Fichiers principaux |
| --- | --- |
| Positionnement du produit | [PRD](PRD.md), [Analyse des besoins](Analyse%20des%20besoins.md), [Cahier des charges](Cahier%20des%20charges.md) |
| Architecture et données | [Architecture](Architecture.md), [Modélisation](Modélisation.md), `../../json/site-data.json`, `../../json/contact-form.json` |
| Implémentation active | `../../index.html`, `../../js/data.js`, `../../js/custom.js`, `../../js/scripts.js` |
| Styles et responsive | `../../css/style.css`, `../../css/responsive.css` |
| Expérience utilisateur | [UX-UI](UX-UI.md) |
| Organisation et responsabilités | [Structure](Structure.md) |
| Suivi des tâches et audit | [Tasks](Tasks.md) |
| Configuration du fournisseur de formulaire | [API Web3Forms](../Extra/Api%20Web3Forms.md) |
| Publication et référencement | [Google Search Console](../Extra/Google%20Search%20Console.md), `../../sitemap.xml`, `../../robots.txt` |

## 8. Règles de mise à jour

Lorsqu'une règle change:

1. Mettre à jour le code ou les données concernées.
2. Mettre à jour cette matrice avec un nouvel identifiant ou l'état réel de l'existant.
3. Répercuter l'évolution dans les documents métier associés.
4. Ajouter ou clôturer l'élément correspondant dans [Tasks](Tasks.md).
5. Mettre à jour le README si les fonctionnalités publiques, l'installation ou les limitations changent.
6. Exécuter les validations disponibles et consigner les réserves non résolues.
