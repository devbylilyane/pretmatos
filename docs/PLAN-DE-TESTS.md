## 1.2 -- Plan de tests | PrêtMatos
(état des tests avant l'ajout des deux nouveaux tests de la partie 1.3)

| Route ou règle | Test unitaire ? | Test d'intégration ? | Commentaire |
|---|---|---|---|
| GET /api/health | Oui | Non | On vérifie que l'API répond bien et affiche sa version |
| GET /api/materiels | Oui | Oui | On vérifie si le matériel s'affiche et s'il est disponible |
| POST /api/prets | Oui | Oui | Vérifie si on peut faire un prêt |
| PUT /api/prets/:id/retour | Oui | Oui | Vérifie si le matériel est bien disponible après son retour |
| Emprunteur vide ou absent (400) | Oui | Non | On ne peut pas emprunter sans renseigner un nom |
| Matériel déjà prêté (409) | Oui | Oui | On ne peut pas emprunter un matériel qui est déjà prêté |
| Prêt déjà rendu (409) | Non | Non | Aucun test trouvé pour le cas où on rend deux fois le même matériel |

## Ce qui n'est pas encore testé
- Le cas où une personne rend deux fois le même prêt,
- Le comportement de l'application si MySQL n'est plus accessible,
- Le cas où deux personnes essaient d'emprunter le même matériel en même temps.

## Recette manuelle sur le staging
Après le déploiement sur le staging, je vérifierai que:

- l'API répond bien sur le port 8090,
- la version affichée correspond à la version déployée,
- la liste du matériel s'affiche correctement
- je peux emprunter un matériel disponible,
- le matériel devient indisponible après le prêt,
- je peux le rendre et qu'il redevient disponible,
- l'application refuse un prêt sans nom, un matériel déjà prêté et un deuxième retour.