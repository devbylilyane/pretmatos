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