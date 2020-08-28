# Service Web

## Installation
- Récupérer l'image via la commande suivante: **docker pull adminsys2tl2grp8/adminsysres:web**
- Lancement de l'image: **docker run -dit -p 80:80/tcp --name=<nom_de_container> docker adminsys2tl2grp8/adminsysres:web**
## Configuration
- Rendez-vous dans le docker shell du container web: docker exec -it <nom_Cde_container> bash
- Les configurations peuvent être faites dans les répertoires suivants: /etc/apache2/sites-available/ et /etc/apache2/sites-enabled/
- Pour plus de pages de web, se rendre dans /var/www/mugisha.ephec-ti.be/
- N'oubliez de relancer le serveur après modifications: service apache2 restart
## Maintenance
- Il est possible de cloner le projet Github: **git clone https://github.com/Rody96/Adminsys2TL2Groupe8.git** pour y effectuer les modifications depuis votre machine. 
- Rendez-vous dans le répertoire Web pour effectuer
- 
## Troubleshooting
- sudo lsof -i:80 pour vérifier si d'autres processus utilisent le port 80 
- logs mis à disposition dans /var/log/apache2