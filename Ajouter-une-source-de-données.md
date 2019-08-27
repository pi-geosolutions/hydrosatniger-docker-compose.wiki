Les données sources supportées par le service sont définies dans la page [hydroweb-data-format](hydroweb-data-format)
Deux cas de figure, selon que la source de données est un service en ligne façon [http://hydroweb.theia-land.fr/](http://hydroweb.theia-land.fr/) ou bien un dossier de fichiers de stations, local.

# Cas d'un service en ligne
Le code a été construit sur le service de données Theia. Si le service s'en rapproche beaucoup ou qu'il est encore à déveloper, cela peut fonctionner.
Deux points d'accès sont nécessaires : 
* un service fournissant la liste des stations disponibles sur la zone d'intérêt. Le résultat doit être similaire à ce qu'on obtient avec [http://hydroweb.theia-land.fr/hydroweb/search?_m=light&lang=fr&basin=Niger&lake=&river=&status=&box=&q=](http://hydroweb.theia-land.fr/hydroweb/search?_m=light&lang=fr&basin=Niger&lake=&river=&status=&box=&q=)
* un service permettant de récupérer les données au format hydroweb txt, l'identifiant de la station étant identifié par la balise {id}. Par exemple, pour hydroweb Théia : http://hydroweb.theia-land.fr/hydroweb/authdownload?products={id}&user=YOURUSERID&pwd=YOURUSERPASSWD&format=txt

# Cas d'un dossier local de fichiers
Le dossier peut être mise à jour à distance, en SFTP, grâce au service ssh
le script [https://raw.githubusercontent.com/pi-geosolutions/hydrosatniger-docker-compose/master/scripts/watch_for_station_update.sh](scripts/watch_for_station_update.sh), prévu pour être exécuté en tâche cron (sur le serveur hôte), va surveiller le contenu du volume ftp_data/stations et le synchroniser avec data/sources/research_stations/stations/txt. Le dossier ftp_data est accessible, en SFTP, sur /ftp_data. Voir le docker-compose.yml pour identifier les volumes montés et leurs chemins.
Pour mettre à jour les données, remplacer le contenu du dossier /ftp_data/stations. Si vous avez configuré les tâches cron, la synchro devrait se faire automatiquement. Sinon, lancer à la main le script watch_for_station_update.sh

Lancer ensuite le script scripts/recompute_stations.sh pour actualiser les fichiers de travail de la source de données