## Voici un liste ordonnée de nos actions

En plus de nous aider à retenir toutes les actions que l'on va faire, elle nous permettra de reprendre de ZERO sachant qu'on est trop pauvre selon OVH pour avoir le droit de faire des backups...

# Installation et accès à Debian 9

Chez OVH, j'ai choisi un VPS SSD 20Go, 2Go RAM, le plus cheap, et j'ai choisi la distribution Debian 9. Pour y accéder, OVH pré-installe SSH (qui normalement n'est pas opérationnel de base), donc on a juste eu besoin de faire ssh username@IP

# Liste plus ou moins ordonnées

Installation de nginx : `apt-get install nginx`

Pour mettre en place un serveur web : 
- Aller dans les config NGINX (/etc/nginx/)
- Supprimer les configs de base (le contenu des dossiers sites-available & sites-enabled)
- Créer une nouvelle config dans sites-available
  - touch gamein
- Configurer dans ce fichier l'accès aux fichiers statiques REACT et au port 3000 pour notre API 
  
        server {

          listen 80;

          location / {

                  root /var/www/gamein-front-reactjs/build;

                  try_files $uri /index.html;

          }

          location /api {

                  proxy_pass "http://localhost:3000";

          }

        }

**Résumé du fichier**

On écoute sur le port 80,

Dans le cas ou l'URL est celle de base (location /) , on déclare le chemin de nos fichiers statiques, et **(try_files) dans le cas ou l'url ne désigne pas un fichier, on redirige la requete vers index.htm** : Comme ça, nos simples requetes http pour aller chercher le JS ou d'autres ressources fonctionnent, mais toutes les autres redirigent vers l'app

Dans le cas ou l'url commence pas /api, on redirige simplement vers le port 3000, ça s'appelle un **reverse proxy**

Pour activer cette configuration, il faudra créer un lien symbolique vers ce fichier de configuration dans “sites-enabled” (utiliser des chemins absolus). Ce dossier contiendra toutes les configurations que nginx devra prendre en compte.

`ln -s /etc/nginx/sites-available/gamein /etc/nginx/sites-enabled/gamein`

Une fois que tout est fait, on doit reload et restart le service Nginx

`systemctl reload nginx`

`systemctl restart nginx`
