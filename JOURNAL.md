# Journal - PrêtMatos

Lilyane SAINDOU - 24/12/2026

## Partie 1.1 -- Lancement du projet

- Vérification des ports 8090 et 8091 sur ma VM Debian : libres
- Création du dépôt public pretmatos sur GitHub puis clonage sur mon Mac
- docker info : Docker fonctionne en arrière-plan
- docker compose up -d --build : les conteneurs sont lancés
- docker compose ps : l'API est démarrée et MySQL est: healthy
- curl http://localhost:3000/api/health : status ok, version dev
- curl http://localhost:3000/api/materiels : erreur interne au premier essai
- npm ci : installation des dépendances avec quelques avertissements
- npm run lint : ils sont tous passés
- npm run test:unit : 17 tests réussis
- npm run test:integration : 4 tests réussis avec les variables DB du README

## Problème que j'ai rencontré

La liste des matériels s'affichait pas au départ

du coup j'ai consulté les logs de l'API avec docker compose logs

et l'erreur affichée était: PUBLIC_KEY_RETRIEVAL_NOT_ALLOWED

ensuite, j'ai vérifié la version de mysql2 (3.27.0) puis je me suis connectée directement à MySQL pour vérifier le contenu de la base

Puis, j'ai vu que les 6 matériels étaient bien présents donc j'ai relancé la commande curl et cette fois la liste s'est affichée comme il faut.

## Partie 2.1 - Couverture des tests

- Création de la branche ajout-ci
- Ajout du seuil de couverture de 70% dans vitest.config.js
- npm run coverage : 95% des lignes couvertes
- J'ai mis le seuil à 99% pour voir si ça bloquait bien
- Une erreur s'est affichée comme prévu: (ERROR: Coverage for lines (95%) does not meet global threshold (99%))
puis j'ai remis le seuil à 70% et relancé la commande avec succès sans erreur

## Partie 3.1 - Correction du Dockerfile

| Catégorie | Problème | Correction |
|---|---|---|
| Sécurité | Mot de passe visible | Suppression du mot de passe |
| Sécurité | Application lancée en root | Ajout de USER node |
| Sécurité | Fichiers sensibles non exclus | Création du .dockerignore |
| Reproductibilité | Version de Node non définie | Utilisation de Node 22 |
| Reproductibilité | Versions des dépendances non garanties | Utilisation de npm ci |
| Performance | Code copié trop tôt | Copie du code après npm ci |
| Performance | Dépendances inutiles en production | Ajout de --omit=dev |
| Exploitation | Démarrage via un shell | Démarrage direct avec Node.js |

## Partie 3.2 - Gestion des secrets

- Retrait du fichier .env du suivi Git avec git rm --cached
- Conservation du fichier .env sur mon ordinateur
- Modification du .gitignore pour éviter son envoi sur GitHub
- Création du fichier .env.example sans mots de passe
- Suppression du mot de passe présent dans le Dockerfile et le README

! les anciens mots de passe restent visibles dans
l'historique Git donc il faut les remplacer