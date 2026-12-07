# Configuration du formulaire de contact

Le formulaire de PGDigital envoie des requêtes JSON depuis le navigateur vers l'endpoint défini dans [`json/contact-form.json`](../../json/contact-form.json). La configuration actuelle utilise Web3Forms. Le site reste statique et ne possède pas de serveur applicatif.

## Configuration

Modifier `json/contact-form.json` pour définir les champs suivants :

| Champ | Rôle |
| --- | --- |
| `endpoint` | URL qui reçoit la requête POST JSON. |
| `accessKey` | Clé d'accès attendue par le fournisseur configuré. Elle est transmise depuis le navigateur et constitue une configuration publique, pas un secret serveur. Ne pas ajouter de secret serveur à ce fichier ni recopier la valeur de la clé dans la documentation. |
| `recipient` | Adresse utilisée par le repli `mailto:` lorsque l'envoi distant n'est pas configuré. |
| `subjectPrefix` | Préfixe de l'objet transmis ou placé dans le message `mailto:`. |
| `storage.draftKey` | Clé `localStorage` qui contient le brouillon. |
| `storage.outboxKey` | Clé `localStorage` qui contient les envois en attente. |
| `storage.maxQueued` | Nombre maximal d'envois conservés localement. |
| `messages` | Libellés affichés pendant les états du formulaire. |

Pour Web3Forms, l'endpoint utilisé est `https://api.web3forms.com/submit`. Configurez la clé dans le tableau de bord du fournisseur et reportez-la dans `accessKey`; vérifiez aussi que le destinataire configuré chez le fournisseur est correct. Ne publiez pas de valeur de clé ni de données de formulaire dans les documents ou les journaux.

## Fonctionnement actuel

- Le navigateur valide les champs requis, vérifie le champ piège anti-spam, puis envoie les données en POST JSON.
- L'envoi n'est considéré comme accepté que si la réponse HTTP est réussie et que son JSON contient `success: true`. Une réponse HTTP 200 seule ne suffit pas.
- Les erreurs réseau, délais dépassés, réponses HTTP 429 et réponses HTTP 5xx peuvent être mises en file locale (maximum configuré) et réessayées au chargement suivant ou au retour de la connexion.
- Les données saisies sont enregistrées comme brouillon dans `localStorage`. Les brouillons et envois en attente n'ont pas de durée d'expiration ni de commande d'effacement dans l'interface.
- Si `endpoint` ou `accessKey` est vide ou indisponible, le formulaire ouvre un lien `mailto:` vers `recipient`. Cela ouvre le logiciel de messagerie de l'utilisateur et ne confirme pas l'envoi.
- En ouverture directe avec `file://`, le navigateur ne permet généralement pas de charger les fichiers JSON. Le contenu statique reste visible et la configuration distante peut ne pas être chargée; le formulaire utilise alors son repli `mailto:`.

## Limites à valider

- Une confirmation positive du fournisseur indique l'acceptation de la requête, pas la livraison finale du courriel.
- Vérifier les conditions, la politique de confidentialité, le traitement des données, les restrictions et les limites du fournisseur avant toute modification de la configuration de production.
- Les brouillons et la file contiennent des données personnelles dans le stockage local du navigateur. Définir leur durée de conservation et une procédure d'effacement avant de présenter cette sauvegarde comme une fonctionnalité pleinement validée.
- Les erreurs non réessayables ne sont pas conservées dans la file. Tester les réponses métier et les scénarios d'échec simulés avant de considérer le parcours de production comme validé.
- Un endpoint de remplacement doit accepter le format envoyé, les en-têtes JSON et les requêtes cross-origin du site. Le seul changement de l'URL ne garantit pas la compatibilité avec un autre fournisseur.
