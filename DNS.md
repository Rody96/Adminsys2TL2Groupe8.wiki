# Service DNS
Il s'agit ici d'une configuration pour un SOA Externe

## Installation
- Récupérer l'image via la commande suivante: **docker pull adminsys2tl2grp8/adminsysres:dns_externe**
- Lancement de l'image: **docker run -dit -p 53:53/udp -p 53:53/tcp --name=<nom_de_container> -h ns adminsys2tl2grp8/adminsysres:dns_externe**
- Démarrage service named(bind9): **docker exec -d <nom_de_container> bash**  

- **Remarque importante: A partir de cette étape pour une raison que j'ignore à ce jour, des espaces inutiles se mettent au début des fichiers de configurations venant du github, il faut donc les retirer manuellement pour qu'ensuite on puisse démarrer le service named. Les fichiers impactés sont named.conf, named.conf.local, named.conf.options et le fichier de zone db.mugisha.ephec-ti.be**  

- Démarrage du service: **service named start**
## Configuration
- En vous rendant dans le docker shell:
**docker exec -it <nom_de_container> bash**
- Puis dans /etc/bind/ vous retrouverez tous les fichiers de configuration ainsi que le fichier de zone **db.mugisha.ephec-ti.be** pour effectuer vos modifications.
- N'oubliez à la fin de relancer bind: **service named restart**
## Validation
Avec le service bind9 lancé dans le container, utiliser l'outil **dig**
## Troubleshooting
- **sudo lsof -i:53** pour vérifier si d'autres processus utilisent le port 53
- named-checkconf pour les fichiers bind9 de configurations: ex: **named-checkconf named.conf.local**
- named-checkzone pour le fichier de zone: **mugisha.ephec-ti.be /etc/bind/db.mugisha.ephec-ti.be**
- Dans le container pour vérifier que le service named a démarré et afficher les éventuelles erreurs qu'il retourne: **named -g** 