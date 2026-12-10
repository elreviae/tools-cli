# 🐳 Docker – Les commandes essentielles

> Aide-mémoire des commandes indispensables pour gérer le cycle de vie des conteneurs, des images, des volumes, des réseaux et des stacks **Docker Compose** au quotidien.

---

### Installation via le dépôt APT officiel (Debian)

```bash
# 1. Installer les prérequis et télécharger la clé GPG officielle de Docker
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL [https://download.docker.com/linux/debian/gpg](https://download.docker.com/linux/debian/gpg) -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# 2. Ajouter le dépôt APT officiel de Docker aux sources du système
echo \
  "deb [arch=\$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] [https://download.docker.com/linux/debian](https://download.docker.com/linux/debian) \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 3. Installer Docker Engine, CLI, containerd et les plugins Buildx / Compose
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 4. Autoriser l'utilisateur courant à exécuter Docker sans sudo (reconnexion requise)
sudo usermod -aG docker \$USER

```



## 1. Informations et état du système

| Commande | Description |
| :--- | :--- |
| `docker --version` | Afficher la version du client Docker installé |
| `docker version` | Afficher les versions détaillées du client et du démon (Engine) |
| `docker info` | Afficher la configuration système globale (conteneurs, images, stockage, réseau) |
| `docker system df` | Afficher l'espace disque utilisé par les images, conteneurs et volumes |
| `docker system events` | Suivre les événements du démon Docker en temps réel |

---

## 2. Gestion des images

| Commande | Description |
| :--- | :--- |
| `docker images` | Lister les images téléchargées en local |
| `docker pull <image>:<tag>` | Télécharger une image depuis un registre (ex. `nginx:alpine`) |
| `docker build -t <nom>:<tag> .` | Construire une image à partir du `Dockerfile` du dossier courant |
| `docker tag <source> <cible>` | Créer un alias ou renommer une image (utile avant un `push`) |
| `docker push <nom>:<tag>` | Envoyer une image locale vers un registre distant |
| `docker history <image>` | Afficher l'historique des couches (*layers*) d'une image |
| `docker rmi <image>` | Supprimer une image locale (`-f` pour forcer) |

---

## 3. Cycle de vie des conteneurs

| Commande | Description |
| :--- | :--- |
| `docker run -d --name <nom> <image>` | Créer et démarrer un conteneur en arrière-plan |
| `docker ps` | Lister uniquement les conteneurs en cours d'exécution |
| `docker ps -a` | Lister **tous** les conteneurs (actifs et arrêtés) |
| `docker start <conteneur>` | Démarrer un conteneur arrêté |
| `docker stop <conteneur>` | Arrêter proprement un conteneur (`SIGTERM`, puis `SIGKILL`) |
| `docker restart <conteneur>` | Redémarrer un conteneur |
| `docker kill <conteneur>` | Forcer l'arrêt immédiat d'un conteneur |
| `docker rm <conteneur>` | Supprimer un conteneur arrêté (`-f` pour supprimer un conteneur actif) |

### Options fréquentes de `docker run`

* `-d` : exécuter en arrière-plan (*detached mode*).
* `-it` : ouvrir un terminal interactif (souvent utilisé avec `sh` ou `bash`).
* `--rm` : supprimer automatiquement le conteneur dès son arrêt.
* `--name <nom>` : attribuer un nom personnalisé au conteneur.
* `-p <hôte>:<conteneur>` : publier un port (ex. `-p 8080:80`).
* `-v <source>:<cible>` : monter un volume nommé ou un dossier hôte (*bind mount*).
* `-e <CLE>=<VALEUR>` : définir une variable d'environnement.
* `--restart unless-stopped` : redémarrer automatiquement le conteneur sauf arrêt manuel.

---

## 4. Interaction, logs et diagnostic

| Commande | Description |
| :--- | :--- |
| `docker exec -it <conteneur> sh` | Ouvrir un shell interactif dans un conteneur actif (`bash` si disponible) |
| `docker logs <conteneur>` | Afficher les journaux d'un conteneur |
| `docker logs -f --tail 100 <conteneur>` | Suivre les 100 dernières lignes de logs en temps réel |
| `docker inspect <conteneur\|image>` | Afficher toutes les métadonnées et la configuration au format JSON |
| `docker stats` | Afficher la consommation CPU, RAM et réseau des conteneurs en direct |
| `docker top <conteneur>` | Lister les processus en cours d'exécution dans le conteneur |
| `docker cp <hôte> <conteneur>:<chemin>` | Copier un fichier/dossier entre l'hôte et le conteneur (fonctionne dans les deux sens) |

---

## 5. Volumes et réseaux

### Volumes (persistance des données)

| Commande | Description |
| :--- | :--- |
| `docker volume ls` | Lister tous les volumes Docker |
| `docker volume create <nom>` | Créer un volume nommé |
| `docker volume inspect <nom>` | Afficher le point de montage réel sur l'hôte (`/var/lib/docker/volumes/...`) |
| `docker volume rm <nom>` | Supprimer un volume inutilisé |

### Réseaux

| Commande | Description |
| :--- | :--- |
| `docker network ls` | Lister les réseaux Docker (`bridge`, `host`, `none`, personnalisés) |
| `docker network create <nom>` | Créer un réseau bridge isolé (avec résolution DNS intégrée entre conteneurs) |
| `docker network inspect <nom>` | Voir les conteneurs connectés et les sous-réseaux attribués |
| `docker network connect <réseau> <conteneur>` | Rattacher un conteneur actif à un réseau |
| `docker network disconnect <réseau> <conteneur>` | Détacher un conteneur d'un réseau |

---

## 6. Docker Compose (v2)

> À exécuter dans le répertoire contenant le fichier `compose.yaml` (ou `docker-compose.yml`).

| Commande | Description |
| :--- | :--- |
| `docker compose up -d` | Créer et démarrer tous les services de la stack en arrière-plan |
| `docker compose up -d --build` | Reconstruire les images locales avant de démarrer les services |
| `docker compose down` | Arrêter et supprimer les conteneurs et réseaux de la stack |
| `docker compose down -v` | Arrêter la stack **et supprimer ses volumes** (attention aux données) |
| `docker compose ps` | Lister l'état des conteneurs de la stack courante |
| `docker compose logs -f` | Suivre les logs de tous les services en temps réel |
| `docker compose pull` | Télécharger les dernières versions des images définies dans le fichier |
| `docker compose restart <service>` | Redémarrer un service spécifique de la stack |
| `docker compose exec <service> sh` | Ouvrir un shell dans un service de la stack |

---

## 7. Nettoyage et maintenance

| Commande | Description |
| :--- | :--- |
| `docker container prune` | Supprimer tous les conteneurs arrêtés |
| `docker image prune` | Supprimer les images orphelines (`<none>`) |
| `docker image prune -a` | Supprimer toutes les images non utilisées par un conteneur |
| `docker volume prune` | Supprimer tous les volumes non rattachés à un conteneur |
| `docker network prune` | Supprimer tous les réseaux inutilisés |
| `docker system prune` | Nettoyer conteneurs arrêtés, réseaux inutilisés et images orphelines |
| `docker system prune -a --volumes` | **Nettoyage complet** : supprime tout ce qui n'est pas utilisé par un conteneur actif |
