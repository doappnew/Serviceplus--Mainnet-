# Déploiement Mainnet — SERVICESPLUS ELECTRIC

Tout est séparé de la version Testnet : dépôt, projet Supabase, service Render, application Pi.

## 1. Base de données (Supabase, projet dédié « Mainnet »)
- Nouveau projet Supabase, distinct de celui du Testnet. Utiliser la chaîne de connexion « pooler » en `DATABASE_URL`.
- Le schéma est appliqué automatiquement à chaque démarrage (`npm run start:render`).

## 2. Hébergement (Render, nouveau compte)
Service web Node 22, build `npm install && npm run build`, start `npm run start:render -w server`.

Variables d'environnement :
| Variable | Valeur |
|---|---|
| `DATABASE_URL`, `DATABASE_SSL` | base Mainnet (SSL actif) |
| `JWT_SECRET` | ≥ 32 caractères aléatoires, propre au Mainnet |
| `PI_API_KEY` | clé API de l'application **Mainnet** (Developer Portal) |
| `REQUEST_FEE_PI` | frais de demande de devis en Pi (défaut `0.5`, `0` = désactivé) |
| `NODE_VERSION` | `22` |
| `STRICT_HEADERS` | `1` quand l'application est stable |

Ne jamais réutiliser les clés du Testnet. Aucune phrase secrète (seed) n'est nécessaire : l'application ne fait que recevoir des paiements.

## 2 bis. Administrateur (dans l'application, onglet Compte)
Il n'y a pas de compte administrateur séparé. L'administrateur est un compte Pi ordinaire qui a le rôle `admin` :
1. Ouvrir l'application dans Pi Browser et se connecter avec Pi (une seule fois).
2. Dans Supabase → SQL Editor du projet Mainnet : `update users set role='admin' where lower(pi_username)=lower('NOM_PI');`
3. Rouvrir l'application : l'onglet **Compte** affiche le lien « Administration » (demandes, clients, techniciens, prestations, finance).
Le rôle est relu en base à chaque appel `/api/admin/*` (403 sinon) ; un client ne peut pas se le donner.

## 3. Pi Developer Portal (Mainnet)
1. Compte Pi avec KYC validé et portefeuille Mainnet actif (le portefeuille du développeur sert aux transferts de l'application).
2. Créer une **nouvelle application Mainnet** ; son URL doit être différente de celle du Testnet.
3. Vérifier l'URL : le fichier `client/public/validation-key.txt` doit contenir la clé affichée par Pi.
4. Renseigner la clé API dans Render (`PI_API_KEY`), compléter la checklist du portail.
5. Contrôle après mise en service : un paiement réel de faible montant, vérifié en base (`payments.status='completed'`, `txid`) et sur l'explorateur Mainnet.

## 4. Avant l'ouverture au public
- Renseigner les prix réels en Pi dans Admin → Prestations (le catalogue démarre « sur devis »).
- Remplacer les photos de marque tierces du catalogue.
- Plan Render payant : disque persistant pour les photos envoyées, pas de mise en veille.
- Relecture juridique des pages Mentions légales, Confidentialité et Conditions.
