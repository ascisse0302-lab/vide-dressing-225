# VIDE DRESSING 225

Marketplace de seconde main en Côte d'Ivoire — projet FRIPERIE DE LUXE.

## Déploiement

- Hébergement cible : Netlify.
- Répertoire de publication : racine du dépôt.
- Fichier d'entrée attendu : `index.html`.
- La configuration `netlify.toml` définit la publication à la racine et le repli des routes vers `index.html`.

## Backend Supabase

- Projet : `jbzkejryejxjmtzlhdny`.
- Tables métier : `profiles`, `products`, `offers`, `orders`, `notifications`, `favorites`.
- La sécurité RLS est activée sur les six tables.
- La base limite à trois offres par acheteur et par article, bloque l'auto-offre et génère les notifications d'offre côté serveur.
- La base limite les annonces à cinq photos maximum. Le stockage accepte JPEG, PNG et WebP jusqu'à 5 Mo par fichier.
- Les comptes nouvellement créés reçoivent le rôle acheteur par défaut.
- Le passage au rôle vendeur doit être accordé par un administrateur ; l'auto-promotion a été désactivée. Une fonction RPC réservée aux administrateurs permet de valider ou retirer le rôle vendeur.
- La fonction Edge `smooth-task` est désactivée fonctionnellement (réponse HTTP 410) et exige un JWT.

## Limites connues de la version actuelle

- Le fichier applicatif `index.html` doit encore être ajouté au dépôt avant le déploiement Netlify.
- Les paiements Orange Money, MTN et Wave ne sont pas encore connectés à des API marchandes : ne pas considérer un paiement comme confirmé sur la seule base d'un écran ou d'une déclaration.
- La livraison Yango reste une simulation et nécessite une intégration officielle.
- Les tests de bout en bout (inscription, publication d'article, photos, offres, commandes et administration) restent à effectuer sur l'URL de préproduction.

Ne jamais placer de clé Supabase `service_role`, de mot de passe ou de secret serveur dans le code du navigateur. Seule la clé publique/publishable peut être utilisée côté client, avec RLS correctement configurée.
