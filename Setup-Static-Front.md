J'ai **git clone** notre projet dans _/var/www/gamein-front-reactjs_: c'est la que nginx devra aller chercher les fichiers statiques (dans /build)

J'ai **npm install** pour les dépendances dans _/var/www/gamein-front-reactjs_

J'ai **npm run build** pour builder l'app dans le dossier _build_

Nginx envoie les fichiers contenus dans _build_ lorsque la requete = /