## GIT : description

Git nous servira a pull le react et l'API node

Plus tard il pourra aussi servir à pull automatiquement les repos lorsque l'un de nous commit


## Installation

`apt-get install git`


## Auto deploiement

Pour cela il suffit de

- Mettre en place un nodejs avec un end point /deploy qui execute un scrip shell
  - Nodejs appelle le script shell avec childprocess
  - le script shell execute les commandes git pull et npm run build

Aller sur github pour ajouter un webhook qui pointera vers /deploy