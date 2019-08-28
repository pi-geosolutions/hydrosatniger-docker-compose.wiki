Pour la synchro entre serveurs, on va utiliser [syncthing](https://syncthing.net)
Ce logiciel open source, très efficace, est aussi très bien documenté sur son site.
Pour configurer syncthing sur une machine ou raccorder deux machines entre elles, se référer à la [doc de syncthing](https://docs.syncthing.net)

# Partager un dossier
## Sur la machine hôte
Dans l'interface de syncthing, cliquer sur Ajouter un partage. Donner un nom permettant de facilement identifier le partage. Fournir le chemin vers le dossier à partager. Attention, il ne s'agit pas du chemin sur le serveur mais le chemin tel que vu dans le conteneur syncthing. Donc bien regarder les volumes montés : quels seront les chemins disponibles.
Ensuite, aller dans l'onglet Partage et cocher le serveur destination. Vous pouvez aussi ajouter des exclusions si certains sous-dossiers ne doivent pas être synchronisés.
Dans l'onglet avancé, choisir le mode de synchro. En général, on voudra le mode Envoi seul (une seule direction)
Puis cliquer sur Enregistrer

## Sur la machine receveuse
Se rendre sur l'interface graphique (port 8384) de syncthing. Un cadre proposant ce nouveau partage devrait bientôt apparaître en haut de la page, vous proposant d'ajouter ou de refuser le partage. Ajouter.
Attention, il faudra préciser le bon chemin. Là encore bien faire attention aux volumes définis sur le conteneur syncthing.

Durant la première synchro en particulier, il est possible qu'un message d'erreur annoncant un problème de connexion apparaisse à plusieurs reprises. Ne pas s'en alarmer, c'est une fausse alarme, c'est juste que la ressource réseau est très prise par la synchro, ne laissant pas la place aux autres communications.

Si le dossier destination n'est pas vide, il est probable que syncthing vous propose d'"annuler les modifications locales". Cela signifie que tout ce qui était déjà présent mais diffère du serveur hôte sera supprimé. En général, c'est ce que vous souhaiterez, mais attention aux fausses manips !


