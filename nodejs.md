## Nodejs

Installer node sur debian c'est assez chiant?...


D'abord on ajoute les sources 

`curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -`

Puis on installe globalement

`sudo apt install -y nodejs`

## Executer

Pour que notre index.js s'ouvre, on va utiliser la commande *forever* .
`forever start index.js`

Cela va créé un service pour index.js qui
- Restera en marche tout le temps
- Restart on crash

Si on travail sur le back il existe la commande : 

`forever -w index.js`

Cette commande permet de reload automatiquement à chaque sauvegarde.