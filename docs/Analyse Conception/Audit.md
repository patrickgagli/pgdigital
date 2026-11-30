# Audit — PGDigital

## 1. Portée

Audit réalisé sur l'état actuel du dépôt: JavaScript actif, contenu HTML, JSON, feuilles de styles, formulaire, stockage local, dépendances vendues et documentation.

L'environnement ne contient aucun fichier Python, manifest Python, suite pytest ou configuration Ruff. Les outils pytest, pytest-asyncio, pytest-cov et Ruff ne s'appliquent donc pas directement à ce projet. Aucun résultat fictif de couverture n'est ajouté.

## 2. Résultats corrigés

| Élément audité | Constat | Correction |
| --- | --- | --- |
| Réponse du formulaire | Toute réponse HTTP 2xx était annoncée comme succès, même avec `success:false` ou JSON invalide. | Lecture du JSON; acceptation uniquement si `body.success === true`. |
| Erreurs définitives du formulaire | Les erreurs 400/422 pouvaient être conservées comme échec réémissable. | Queue réservée aux erreurs réseau, 429, 5xx et timeouts. |
| Absence de timeout | Les requêtes JSON et formulaire pouvaient rester en attente sans bornage. | Timeout 8 s pour les JSON et 15 s pour le formulaire. |
| `localStorage` | Les erreurs d'écriture ou de suppression étaient silencieuses. | Retours booléens et états explicites pour stockage interdit ou saturé. |
| Formulaire avant initialisation | Une soumission native pouvait agir avant le chargement complet de la configuration. | Repli HTML `mailto:` en action native en `POST text/plain`. |
| Préchargeur | Le contenu pouvait rester masqué si l'événement `load` était retardé ou bloqué. | Fermeture automatique du préchargeur après 5 s. |
| Thème sombre | Lecture ou écriture de `localStorage` pouvait provoquer une exception. | Lecture/écriture protégées par `try/catch`; préférence session conservée. |
| Structure HTML | Absence de repère `main`, de `h1` visible et de lien d'évitement. | Ajout de `main`, d'un `h1`, d'un lien d'évitement et d'un bouton natif de défilement. |
| Mouvement | Les animations automatiques n'étaient pas neutralisées par la préférence système. | Ajout d'une règle `prefers-reduced-motion: reduce`. |
| Liens sociaux du repli | Trois liens génériques restaient visibles en cas d'ouverture locale sans JSON. | Le conteneur statique est vidé; les liens JSON restent vides jusqu'à validation. |

## 3. Vulnérabilités et risques restants

| Niveau | Élément | Évaluation | Suivi |
| --- | --- | --- | --- |
| Moyen | Endpoint Web3Forms côté client | La clé est publique par conception; les restrictions, quotas, transfert, conservation et domaine autorisé restent à valider. | S02/MR-24 |
| Moyen | Stockage des données personnelles | Le brouillon et la file peuvent rester jusqu'à décision explicite de conservation. | S02/MR-23 |
| Moyen | Dépendances tierces | Alpine utilise une version flottante `3.x.x`; Bootstrap Icons, jQuery et fonts tierces sont externes ou anciens. | S01/S03 |
| Moyen | CSP et en-têtes | GitHub Pages ne permet pas la configuration libre de tous les en-têtes depuis ce dépôt. | S03 |
| Faible | Consentement aux cookies | Les fichiers présents ne sont pas intégrés ni reliés à une API; ils ne doivent pas être décrits comme actifs. | Décision DEC-03 |
| Faible | Métadonnées sociales | Open Graph/Twitter Card restent absents. | TS-04 |
| Faible | Profils sociaux | Les profils JSON sont vides; aucune preuve de compte réel n'est présente. | M01/MR-38 |

## 4. Points déjà maîtrisés

- Les textes JSON sont insérés avec `textContent`.
- Les URL dynamiques sont limitées aux schémas HTTP(S) et `mailto:` par le rendu JSON.
- Aucun secret serveur n'a été ajouté au dépôt.
- Le champ piège `company` reste présent mais n'est pas présenté comme une protection serveur.
- Les bibliothèques vendues ne sont pas modifiées directement.
- Les styles généraux et responsive conservent leurs responsabilités actuelles.

## 5. Validation

Exécuter après toute modification JavaScript ou HTML:

```powershell
node --check js/custom.js
node --check js/data.js
node --check js/scripts.js
node --check js/cookie_consent.js
npx --yes html-validate@latest index.html
```

Recettes supplémentaires:

- formulaire avec succès métier, `success:false`, JSON invalide, HTTP 400/429/503 et timeout;
- stockage local autorisé, interdit et plein;
- JSON accessible, lent, absent ou invalide;
- ouverture HTTP et `file://`;
- JavaScript désactivé ou CDN indisponible;
- navigation et menu à 1440 × 900, 390 × 844 et 320 px;
- zoom 200 %, clavier, lecteur d'écran, contraste et mouvement réduit;
- aucun envoi réel sans accord explicite du propriétaire.
