## NGINX : Objectifs

Nginx écoutera sur les ports 80 (et 443 si on arrive à faire l'étape du certificat SSL)

Son rôle sera de rediriger les requêtes vers les bons services


- http://gamein.fr/  ->  Fichiers statiques

- http://gamein.fr/api/:request  ->  Node

| Requete | Objectif |
| --- | --- |
| gamein.fr  | Fichiers statiques REACT |
| gamein.fr/api/:req | Vers le port 3000 (ou port de node) |

## Mise en place

D'abord on installe le package

`apt-get install nginx`

Les service est directement lancé, et les config se trouvent dans /etc/nginx

De base, une configuration existe et renvoie les requetes sur le port 80 vers des fichiers statiques dans /var/www/