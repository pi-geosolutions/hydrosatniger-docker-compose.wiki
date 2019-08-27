Changer le nom de domaine du service devrait être assez simple : 
* faire pointer les enregistrements DNS sur le serveur
* changer la variable d'environnement HOSTNAME dans docker-compose.yml
* détruire les conteneurs (`docker-compose down`) puis les recréer (`docker-compose up -d`)