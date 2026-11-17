# Domaines métier — PGDigital

## Identification du document

| Information | Valeur |
| --- | --- |
| Produit | PGDigital — portfolio personnel à orientation DevOps |
| Propriétaire / commanditaire | Patrick G. |
| Statut | Cartographie de travail, à valider par le propriétaire |
| Version | 0.2 |
| Date de mise à jour | 2026-11-17 |
| Documents associés | [Analyse des besoins](Analyse%20des%20besoins.md), [PRD](PRD.md), [Architecture](Architecture.md), [Notes](../Extra/Notes.md) |

> Cette cartographie porte sur les responsabilités métier du portfolio et de sa maintenance. Elle ne décrit pas l’organisation professionnelle de Patrick ni ne confirme son expérience ou sa maîtrise des domaines DevOps cités dans les contenus. Les fonctions « actuelles » sont celles documentées dans le dépôt; les évolutions souhaitées restent des cibles à réaliser ou à valider.

## 1. Objectif et périmètre

**Objectif :** clarifier les responsabilités du produit, les échanges entre visiteurs, propriétaire et mainteneurs, et les sujets à arbitrer avant de publier le repositionnement DevOps.

**Inclus :**

- la présentation du profil, des compétences et des preuves publiables;
- la découverte et l’évaluation du profil par les visiteurs;
- la prise de contact;
- la mise à jour éditoriale et la publication du site statique;
- les capacités transversales nécessaires à ces parcours.

**Exclus :**

- la gestion opérationnelle des projets clients ou des systèmes DevOps de Patrick;
- la réalisation de prestations ou l’exploitation de systèmes pour des clients;
- un espace administrateur, un backend, une base de données ou une gestion de comptes;
- le consentement aux cookies, qui n’est pas intégré au site actuel.

**Sources et limites :** cette synthèse s’appuie sur le code et la documentation du dépôt, notamment le PRD 1.2 du 2026-11-08 et l’Analyse des besoins 1.1 du 2026-11-10. Aucun entretien ou atelier métier n’est consigné; les responsabilités, priorités et règles éditoriales restent à confirmer par le propriétaire.

## 2. Vue d’ensemble des domaines

| ID | Domaine métier | Responsabilité / valeur apportée | Activités principales | Parties prenantes | Périmètre / statut |
| --- | --- | --- | --- | --- | --- |
| DOM-01 | Profil et preuves professionnelles | Présenter un profil exact et compréhensible, étayé par des compétences et réalisations que le propriétaire a validées. | Maintenir le profil, qualifier les compétences, sélectionner et documenter les projets publiables. | Propriétaire; recruteurs et responsables techniques; clients potentiels. | Inclus. Le contenu actuel reste principalement généraliste; le repositionnement et ses preuves sont à compléter et valider. |
| DOM-02 | Découverte et évaluation du portfolio | Permettre aux visiteurs de comprendre le positionnement, d’examiner les informations pertinentes et de trouver le moyen de contact. | Parcourir les sections, consulter les compétences et projets, utiliser l’interface sur ordinateur ou mobile. | Visiteurs; propriétaire; mainteneurs. | Inclus. Site monopage existant; la clarté du contenu cible DevOps reste à valider. |
| DOM-03 | Prise de contact | Permettre à un visiteur de transmettre une demande et lui indiquer honnêtement ce qui est arrivé à son message. | Saisir et valider les coordonnées et le message; soumettre au service configuré ou proposer un email prérempli; traiter les erreurs. | Visiteur; propriétaire; fournisseur de formulaire éventuel. | Inclus. Formulaire et repli `mailto:` documentés; fiabilité, confidentialité et durée de conservation restent à confirmer ou à améliorer. |
| DOM-04 | Gestion éditoriale et publication | Maintenir et publier un portfolio statique cohérent, sans backend ni compilation obligatoire. | Modifier les données JSON et leur repli HTML, vérifier les contenus et ressources, contrôler puis publier les fichiers. | Propriétaire; mainteneurs. | Inclus. Fichiers statiques et publication GitHub Pages documentés; processus d’approbation et procédure de publication à préciser. |

### Carte des domaines

```text
DOM-04 Gestion éditoriale et publication
   | fournit et publie le contenu validé
   v
DOM-01 Profil et preuves professionnelles
   | alimente
   v
DOM-02 Découverte et évaluation du portfolio
   | permet d’accéder à
   v
DOM-03 Prise de contact
   | transmet la demande, selon la configuration
   +--> Propriétaire du portfolio
   +--> Service de formulaire externe ou application email du visiteur
```

Cette carte représente les responsabilités et échanges fonctionnels; elle ne constitue pas un schéma d’architecture technique.

## 3. Fiches détaillées des domaines

### DOM-01 — Profil et preuves professionnelles

| Information | Description |
| --- | --- |
| Responsabilité | Présenter les informations du profil et les preuves professionnelles autorisées et validées. |
| Valeur apportée | Aider le visiteur à comprendre le parcours, les compétences réellement pratiquées et la contribution de Patrick. |
| Responsable métier | Propriétaire du portfolio; validation nominative des contenus à confirmer. |
| Statut | Inclus; contenu DevOps cible à compléter et valider. |

**Activités :**

- maintenir le profil, les services, compétences et outils présentés;
- distinguer expérience professionnelle, projets personnels ou de formation et apprentissage;
- documenter les projets publiés : contexte, rôle personnel, approche, résultats vérifiables et limites;
- vérifier les autorisations et retirer les informations confidentielles ou appartenant à des tiers.

**Concepts métier :**

- **Compétence qualifiée :** compétence présentée avec un niveau ou un contexte validé, sans déduire une maîtrise de la seule mention d’un outil.
- **Étude de cas :** description d’un projet réel et autorisé, identifiant le contexte, la contribution personnelle et les éléments de résultat pouvant être vérifiés.
- **Preuve publiable :** élément qui étaye une affirmation et dont la publication est autorisée.

**Règles connues :**

- Toute affirmation de compétence, d’expérience, de certification ou de résultat doit être confirmée par le propriétaire.
- Une technologie listée dans les notes ou dans un document de référence n’est pas, à elle seule, une preuve de compétence acquise.
- Ne publier aucun secret, identifiant, donnée client ou détail opérationnel non autorisé.

### DOM-02 — Découverte et évaluation du portfolio

| Information | Description |
| --- | --- |
| Responsabilité | Présenter les contenus de manière navigable et adaptée afin que les visiteurs puissent évaluer le profil. |
| Valeur apportée | Rendre le profil, les compétences, les preuves et le moyen de contact faciles à trouver et à comprendre. |
| Responsable métier | Propriétaire pour le contenu; responsabilités de conception et de maintenance à confirmer. |
| Statut | Inclus; page statique existante à six sections. |

**Activités :**

- parcourir Accueil, À propos, Services, Compétences, Outils et Contact;
- consulter les contenus sur mobile ou ordinateur et utiliser les commandes d’interface;
- accéder aux études de cas et au formulaire de contact;
- afficher un contenu utile lorsque les fichiers JSON ne sont pas accessibles.

**Concepts métier :**

- **Visiteur cible :** recruteur, responsable technique ou client potentiel; ordre de priorité à confirmer.
- **Section :** partie du portfolio servant un besoin de découverte; les six sections actuelles ne constituent pas nécessairement les catégories métier finales.

**Règles connues :**

- Les informations principales doivent rester consultables dans le repli HTML si les JSON ne sont pas chargés.
- L’interface ne doit pas laisser entendre qu’un service, une disponibilité ou une garantie est confirmé sans validation.
- L’accessibilité, l’adaptation mobile et la compréhension des contenus sont des exigences à vérifier, pas des qualités présumées acquises.

### DOM-03 — Prise de contact

| Information | Description |
| --- | --- |
| Responsabilité | Recueillir une demande de contact et informer le visiteur du résultat réel de sa soumission. |
| Valeur apportée | Donner au visiteur un moyen explicite de joindre le propriétaire sans annoncer un succès non confirmé. |
| Responsable métier | Propriétaire du portfolio; fournisseur externe si l’envoi distant est activé. |
| Statut | Inclus. Le fournisseur, ses conditions et le traitement des données sont à confirmer. |

**Activités :**

- recueillir les coordonnées et le message nécessaires à la demande;
- vérifier les champs requis et le format de l’adresse email;
- envoyer la demande au service configuré ou préparer un email via `mailto:`;
- informer du succès, du rejet, de l’échec ou du recours au client email.

**Concepts métier :**

- **Demande de contact :** coordonnées et message soumis par un visiteur pour joindre le propriétaire.
- **Configuration d’envoi :** paramètres publics côté client décrivant le service de formulaire; ils ne constituent pas un secret serveur.
- **Repli email :** ouverture d’un message prérempli dans l’application email du visiteur; cela ne prouve pas que le message a été envoyé.

**Règles connues :**

- Un succès HTTP seul ne suffit pas à confirmer l’acceptation métier du message.
- Ne pas annoncer qu’un brouillon ou une demande est sauvegardé si l’écriture locale a échoué.
- La persistance locale, sa durée, l’information donnée au visiteur et l’effacement doivent être décidés avant de maintenir une sauvegarde automatique.
- Ne pas exposer les données du formulaire dans l’URL.

### DOM-04 — Gestion éditoriale et publication

| Information | Description |
| --- | --- |
| Responsabilité | Maintenir les sources de contenu et publier une version cohérente du portfolio statique. |
| Valeur apportée | Permettre des mises à jour simples tout en préservant un rendu utile en HTTP et en ouverture directe. |
| Responsable métier | Propriétaire et mainteneurs du dépôt; rôles et procédure d’approbation à confirmer. |
| Statut | Inclus. Publication statique sur GitHub Pages documentée. |

**Activités :**

- mettre à jour `json/site-data.json` et les contenus correspondants dans `index.html`;
- valider les affirmations, preuves, autorisations, liens et ressources avant publication;
- vérifier le chargement JSON en HTTP et le repli statique;
- publier les fichiers statiques sur GitHub Pages.

**Concepts métier :**

- **Source éditoriale :** fichier JSON utilisé pour le contenu chargé par le site en HTTP.
- **Repli statique :** contenu HTML embarqué dans `index.html`, consultable lorsque le chargement JSON échoue ou n’est pas disponible.
- **Publication :** mise à disposition des fichiers statiques; la procédure opérationnelle exacte reste à documenter.

**Règles connues :**

- Toute mise à jour de contenu doit préserver la cohérence entre JSON et repli HTML.
- Les données de configuration servies au navigateur sont publiques; aucune clé secrète serveur ne doit y être placée.
- Les fichiers d’expérimentation sur le consentement aux cookies ne sont pas une fonction active du produit.

## 4. Relations et échanges entre domaines

| Domaine source | Domaine destinataire | Échange / dépendance | Information ou événement transmis | Règle ou question à confirmer |
| --- | --- | --- | --- | --- |
| DOM-04 | DOM-01 | Mise à jour éditoriale | Profil, compétences, services et études de cas | Le propriétaire valide les affirmations, preuves et autorisations avant publication. |
| DOM-01 | DOM-02 | Présentation du contenu | Informations du profil et preuves sélectionnées | Les contenus doivent distinguer faits confirmés, expérience, projets de formation et apprentissage. |
| DOM-02 | DOM-03 | Passage à l’action | Intention d’un visiteur de joindre le propriétaire | Le parcours Contact doit rester découvrable et utilisable sur mobile et clavier. |
| DOM-03 | Propriétaire | Transmission d’une demande | Coordonnées et message soumis | Destinataire, service, traitement et conservation à confirmer; ne pas garantir la livraison d’un email. |
| DOM-03 | Fournisseur de formulaire / application email | Transmission externe ou repli | Soumission JSON ou message prérempli | Le contrat du fournisseur et le résultat métier doivent être vérifiés; `mailto:` ne confirme pas l’envoi. |
| DOM-04 | DOM-02 | Publication et disponibilité | Fichiers HTML, JSON, styles et scripts | Vérifier les deux modes de contenu et la procédure de publication avant mise en ligne. |

## 5. Capacités transversales

| Capacité | Domaines concernés | Traitement / responsable de référence | Statut ou question ouverte |
| --- | --- | --- | --- |
| Exactitude et validation éditoriale | DOM-01, DOM-02, DOM-04 | Propriétaire du portfolio | Valider chaque affirmation et les autorisations de publication. |
| Accessibilité et expérience responsive | DOM-02, DOM-03 | Mainteneurs; validation par le propriétaire | Contrôles clavier, lecteurs d’écran et tailles d’écran à poursuivre selon les critères du PRD. |
| Confidentialité et minimisation des données | DOM-03, DOM-04 | Propriétaire; fournisseur externe pour son propre traitement | Durée, effacement, information et conditions du fournisseur à confirmer. |
| Résilience du contenu | DOM-02, DOM-04 | Mainteneurs | Préserver le repli HTML et vérifier le chargement des JSON. |
| Sécurité des contenus publiés | DOM-01, DOM-03, DOM-04 | Propriétaire et mainteneurs | Écarter les secrets, données de tiers et contenus non autorisés; conserver un rendu textuel sûr. |
| Référencement et découvrabilité | DOM-02, DOM-04 | Mainteneurs | Vérifier les URL publiques et les ressources de référencement à chaque évolution de publication. |

## 6. Questions et décisions à suivre

| Question / décision | Domaines concernés | Responsable | Statut |
| --- | --- | --- | --- |
| Quel public est prioritaire et quels sont les services effectivement proposés? | DOM-01, DOM-02 | Propriétaire | À confirmer |
| Quelles expériences, compétences, études de cas, contributions et preuves peuvent être publiées? | DOM-01, DOM-02 | Propriétaire | À confirmer avant publication |
| Qui valide les contenus et les autorisations avant mise en ligne? | DOM-01, DOM-04 | Propriétaire / mainteneurs | Rôles à préciser |
| Quel fournisseur et quel destinataire sont prévus pour l’envoi distant? | DOM-03 | Propriétaire | À confirmer |
| Quelle information, durée de conservation, possibilité d’effacement et règle de reprise s’appliquent aux données locales du formulaire? | DOM-03 | Propriétaire | À décider |
| Quelle est la procédure de publication, de vérification et de retour arrière? | DOM-04 | Mainteneurs | À documenter |
| Quels objectifs mesurables permettent d’évaluer la clarté du portfolio et la qualité des demandes de contact? | DOM-02, DOM-03 | Propriétaire | Référence et cibles non définies |

## 7. Validation

La cartographie est fondée sur la documentation et l’implémentation constatées. Elle n’a pas encore été validée en entretien ou atelier métier.

| Validateur | Rôle | Date | Validation / remarques |
| --- | --- | --- | --- |
| Patrick G. | Propriétaire / commanditaire | À confirmer | À compléter |

## 8. Historique des versions

| Version | Date | Auteur | Modifications |
| --- | --- | --- | --- |
| 0.1 | — | — | Modèle générique à compléter. |
| 0.2 | 2026-11-17 | Copilot | Cartographie adaptée au périmètre PGDigital; domaines, échanges et capacités transversales alignés sur le PRD et l’Analyse des besoins; distinction entre l’existant et la cible à valider. |
