# Service DNS
Il s'agit ici d'une configuration pour un SOA Externe

## Installation
- Récupérer l'image via la commande suivante: **docker pull adminsys2tl2grp8/adminsysres:dns_externe**
- Lancement de l'image: **docker run -dit -p 53:53/udp -p 53:53/tcp --name=<nom_de_container> -h ns docker adminsys2tl2grp8/adminsysres:dns_externe**
- Démarrage service named(bind9): **docker exec -d <nom_de_container> bash**  
- Démarrage du service: **service named start**
## Configuration

## Maintenance