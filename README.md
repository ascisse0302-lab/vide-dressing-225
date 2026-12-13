# VIDE DRESSING 225

Marketplace de seconde main en Côte d'Ivoire — projet FRIPERIE DE LUXE.

## Environnements

- Production : projet Supabase `jbzkejryejxjmtzlhdny` — ne pas modifier pendant les tests.
- Préproduction : projet Supabase `lwsjenfurlbklvehskab`.
- Branche de code de test : `staging-vd225`.
- Hébergement cible : Netlify, publication à la racine du dépôt (`index.html`).
- Le déploiement de préproduction doit être séparé du site de production.

## Backend de préproduction

- Projet Supabase : `lwsjenfurlbklvehskab` (région eu-west-3).
- Tables métier : `profiles`, `products`, `offers`, `orders`, `notifications`, `favorites`, `seller_applications`.
- RLS activée sur les sept tables.
- Trois offres maximum par acheteur et par article, contrôlées par déclencheur SQL.
- Cinq photos maximum par annonce ; stockage public des images dans `vd225-images`, JPEG/PNG/WebP, 5 Mo maximum par fichier.
- Les comptes créés reçoivent le rôle acheteur par défaut.
- Le rôle vendeur doit être approuvé par un administrateur.
- Les fonctions RPC de commande, d'offre et de notification appliquent des contrôles d'accès.

## Limites connues avant les tests

- Les tests fonctionnels de bout en bout restent à effectuer : inscription, connexion, demande vendeur, approbation, publication, photos, offres, favoris, commandes et notifications.
- La configuration email/SMTP de la préproduction doit être vérifiée séparément ; elle ne reprend pas automatiquement les paramètres du projet de production.
- Les paiements Orange Money, MTN et Wave restent simulés tant que CinetPay n'est pas connecté.
- La livraison Yango reste simulée et nécessite une intégration officielle.
- Le site de production Netlify ne doit pas être modifié pour ces essais.

Ne jamais placer de clé Supabase `service_role`, de mot de passe ou de secret serveur dans le code du navigateur. Seule une clé publique/publishable peut être utilisée côté client, avec RLS correctement configurée.
