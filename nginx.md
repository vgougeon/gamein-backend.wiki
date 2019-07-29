## Mise en place d'nginx

Nginx écoutera sur les ports 80 (et 443 si on arrive à faire l'étape du certificat SSL)

Son rôle sera de rediriger les requêtes vers les bons services


- http://gamein.fr/  ->  Fichiers statiques

- http://gamein.fr/api/:request  ->  Node

| Requete | Objectif |
| --- | --- |
| gamein.fr  | Fichiers statiques REACT |
| gamein.fr/api/:req | Vers le port 3000 (ou port de node) |