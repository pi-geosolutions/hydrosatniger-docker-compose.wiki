Les instructions ci-dessous on été testée avec une Debian 9 sur un serveur x86-64 bits

# Configuration de base
Installer les paquets suivants:
* vim
* git

# Installer Docker
Installer docker suivant les instructions officielles : https://docs.docker.com/install/linux/docker-ce/debian/
Installer docker-compose : https://docs.docker.com/compose/install/
Déplacer le dossier docker dans /home/docker (espace disque limité dans le volume /, or docker est gourmand en espace disque). Instructions sur https://docs.docker.com/config/daemon/systemd/
On va aussi configurer la rotation des logs (cf https://docs.docker.com/config/containers/logging/configure/ )
Editer le fichier /etc/docker/daemon.json et y placer 
```
{
	"data-root": "/home/docker",
     "log-driver": "json-file",
	"log-opts": {
	     "max-size": "10m",
	     "max-file": "3",
	     "labels": "production_status",
	     "env": "os,customer"
	}
}
```
Redémarrer docker : `systemctl restart docker`
Vérifier le changement via `docker info`

# Copier les fichiers
Cloner le contenu du dossier d’installation hydrosatniger dans /home/projects/hydrosatniger :
```
mkdir -p /home/projects && cd /home/projects
git clone git@github.com:pi-geosolutions/hydrosatniger-docker-compose.git hydrosatniger
cd hydrosatniger
```

# configurer la composition
Lire le fichier readme.md dans la racine du dépôt

# démarrer et tester
se rendre sur http://[mondomaine.org]/ et vérifier que la carte s'affiche
Sinon, vous pouvez tester différentes adresses pour cerner le pb : 
* http://[mondomaine.org]/ est le point d'accès du frontend.
* http://[mondomaine.org]/api/v1/sources est u point d'accès à l'api du backend
* http://[mondomaine.org]:81/ est la racine du tileserver
* http://[mondomaine.org]:8384/ est l'ui d'admin de syncthing
