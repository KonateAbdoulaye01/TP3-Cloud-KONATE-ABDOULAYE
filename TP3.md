# Compte rendu TP3 - Application multi-services avec Docker Compose

**Étudiant :** KONATE ABDOULAYE  
**Enseignant :** DR BAKAYOKO IBRAHIMA  
**Séance :** 4 - Applications multi-services et stockage objet  
**Date :** 23 novembre 2026  
**Environnement :** VM Ubuntu 26.04.1, Docker Compose, Flask, PostgreSQL 17 et MinIO

## Objectif

Ce TP déploie trois services avec Docker Compose : une API Flask, une base PostgreSQL pour les métadonnées et MinIO pour le stockage des fichiers. Les essais vérifient leur communication, la persistance et la gestion des secrets.

## Architecture obtenue

- **API Flask** : reçoit les requêtes sur le port 5000.
- **PostgreSQL 17** : conserve les métadonnées. Son port 5432 n’est pas publié sur l’hôte.
- **MinIO** : stocke les objets dans le bucket fichiers. Le port S3 9000 reste interne ; la console est publiée sur 9001.
- **Réseau Compose** : tp3_default.
- **Volumes nommés** : tp3_db-data et tp3_minio-data.

## Partie 0 - Préparation de la VM

La VM ubuntu-srv était arrêtée. Sa mémoire est passée de 2 048 à 3 072 Mo. La règle NAT du port 9001 a été ajoutée ; les règles SSH 2222 et API 5000 existaient déjà. Le démarrage headless a échoué, puis le démarrage graphique a réussi et la connexion SSH a abouti.

Dans Ubuntu, le dossier projet a été préparé et les images téléchargées :

    mkdir -p ~/tp3 && cp -r ~/api ~/tp3/api
    cd ~/tp3
    docker pull postgres:17
    docker pull cgr.dev/chainguard/minio:latest

La première tentative de téléchargement MinIO a échoué sur une réinitialisation réseau. Une nouvelle tentative a terminé le téléchargement.

## Partie 1 - Services et réseau

Le fichier Compose a été validé avec docker compose config -q, sans message d’erreur. La commande docker compose up -d --build a créé les trois conteneurs, le réseau et les volumes. L’état a été vérifié avec :

    docker compose ps

![Capture d’écran : état des trois services Compose](TP3_preuves/01_services_compose.png)

| Conteneur | État observé | Ports publiés |
|---|---|---|
| tp3-api-1 | Up | 5000 |
| tp3-db-1 | Up (healthy) | aucun |
| tp3-minio-1 | Up | 9001 |

L’API renvoyait le message « API fil rouge ». Le journal MinIO annonçait l’API S3 sur 9000 et la console Web sur 9001.

Les adresses ont été relevées avec docker network inspect tp3_default. La commande a affiché les conteneurs et leurs adresses IP :

![Capture d’écran : adresses IP sur le réseau tp3_default](TP3_preuves/02_reseau_ips.png)

| Service | Adresse |
|---|---|
| db | 172.18.0.3 |
| api | 172.18.0.4 |
| minio | 172.18.0.2 |

Depuis l’API, le nom db se résolvait en 172.18.0.3 et minio en 172.18.0.2. Le test nc -zv localhost 5432 a renvoyé Connection refused. Depuis le conteneur db, SELECT version() a confirmé PostgreSQL 17.12.

### Réponses aux questions de la partie 1

**Q1. Noms des conteneurs et préfixe**  
Les conteneurs étaient tp3-api-1, tp3-db-1 et tp3-minio-1. Compose a déduit le préfixe tp3 du nom du projet, associé au dossier ~/tp3.

**Q2. Adresses et résolution**  
Les adresses observées étaient 172.18.0.3 pour db, 172.18.0.4 pour api et 172.18.0.2 pour minio. Depuis l’API, le nom db se résolvait en 172.18.0.3. Les adresses peuvent changer quand le réseau est recréé, contrairement aux noms de service.

**Q3. Port 5432**  
Le port n’était pas joignable sur localhost, car il n’était pas publié. Seuls les services du réseau Compose peuvent accéder à la base. Cette restriction réduit l’exposition, comme une base placée dans un sous-réseau privé du cloud.

**Q4. Healthcheck**  
Le healthcheck exécute pg_isready pour vérifier que PostgreSQL accepte les connexions. La condition service_healthy retarde le démarrage de l’API jusqu’à ce que la base soit prête. Sans cette vérification, l’API pourrait démarrer trop tôt.

## Partie 2 - Persistance

La table de test a été créée et la valeur bonjour TP3 insérée avec :

    docker compose exec db psql -U app -d app -c "CREATE TABLE test (msg TEXT); INSERT INTO test VALUES ('bonjour TP3');"

![Capture d’écran : création de la table et insertion de bonjour TP3](TP3_preuves/03_creation_table.png)

Après docker compose down, les conteneurs et le réseau ont disparu, mais les volumes sont restés. Après docker compose up -d, la vérification suivante a encore renvoyé la ligne :

    docker compose exec db psql -U app -d app -c "SELECT * FROM test;"

![Capture d’écran : bonjour TP3 retrouvé après docker compose down](TP3_preuves/04_persistance_down.png)

Le point de montage de tp3_db-data était /var/lib/docker/volumes/tp3_db-data/_data. La commande sudo du -sh a affiché 47M. docker system df -v a indiqué environ 48,39 Mo pour ce volume.

Après docker compose down -v, les volumes ont été supprimés. Une fois les services recréés, cette vérification a renvoyé ERROR: relation "test" does not exist :

    docker compose exec db psql -U app -d app -c "SELECT * FROM test;"

![Capture d’écran : la table test n’existe plus après down -v](TP3_preuves/05_perte_down_v.png)

| Action | Conteneurs et réseau | Volumes | Ligne de test |
|---|---|---|---|
| docker compose down | supprimés | conservés | conservée |
| docker compose down -v | supprimés | supprimés | perdue |

### Réponses aux questions de la partie 2

**Q1. Différence entre down et down -v**  
down supprime les conteneurs et le réseau, mais garde les volumes. down -v supprime aussi les volumes et les données.

**Q2. Emplacement et équivalent cloud**  
Les données PostgreSQL se trouvaient dans le volume Docker sous /var/lib/docker/volumes/tp3_db-data/_data. L’équivalent cloud est un volume de stockage bloc persistant attaché à une VM.

**Q3. Risque en production**  
down -v efface les volumes. Sans sauvegarde restaurable, une erreur de manipulation peut entraîner une perte définitive des données.

## Partie 3 - API, base et stockage objet

Les dépendances de l’API ont été remplacées par Flask, Psycopg et Boto3, puis l’image API reconstruite. Le journal a affiché « Base et stockage prêts ». La route /sante a été vérifiée avec :

    curl -s http://localhost:5000/sante

Elle a renvoyé {"base":"ok","stockage":"ok"}.

![Capture d’écran : résultat de la route de santé](TP3_preuves/06_sante_api.png)

Les deux fichiers de test ont été déposés depuis Ubuntu :

    echo "Relevé de notes fictif" > releve.txt
    curl -s -F "fichier=@releve.txt" http://localhost:5000/fichiers
    curl -s -F "fichier=@/etc/hostname" http://localhost:5000/fichiers

releve.txt a reçu l’identifiant 1 et la taille 24 octets. hostname a reçu l’identifiant 2 et la taille 11 octets. Les clés MinIO incluaient un identifiant aléatoire. GET /fichiers a listé les deux fichiers. GET /fichiers/1 a renvoyé « Relevé de notes fictif ». Une requête avec le champ autre a renvoyé l’erreur « champ 'fichier' manquant ».

La requête SQL suivante a confirmé les métadonnées :

    docker compose exec db psql -U app -d app -c "SELECT id, nom, cle, taille FROM fichiers;"

![Capture d’écran : lignes de fichiers dans PostgreSQL](TP3_preuves/07_metadonnees_postgresql.png)

| id | nom | taille |
|---:|---|---:|
| 1 | releve.txt | 24 octets |
| 2 | hostname | 11 octets |

La console MinIO et la vérification Boto3 list_buckets() ont confirmé le bucket fichiers. La console affichait les objets de test :

![Capture d’écran : bucket fichiers dans MinIO](TP3_preuves/08_bucket_minio.png)

La photo WhatsApp Image 2026-11-23 at 19.07.44.jpeg a été envoyée depuis une fenêtre PowerShell Windows avec :

    curl.exe -F "fichier=@C:\Users\maestro\OneDrive\Dokumenter\INTRODUCTION AU CLOUD\WhatsApp Image 2026-11-23 at 19.07.44.jpeg" http://127.0.0.1:5000/fichiers

L’API a renvoyé l’identifiant 3 et une taille de 117 437 octets.

![Capture d’écran : réponse de l’API après le dépôt de la photo](TP3_preuves/09_depot_photo.png)

L’URL http://127.0.0.1:5000/fichiers/3 a affiché l’image dans le navigateur :

![Capture d’écran : photo lue depuis l’API](TP3_preuves/10_photo_lue_api.png)

### Incident observé

Une requête a renvoyé HTTP 500 après la fermeture de la connexion PostgreSQL. L’API envoie l’objet à MinIO avant d’insérer les métadonnées dans PostgreSQL. La console a montré un objet de 11 octets en plus des deux lignes SQL. Cet objet est probablement resté après l’échec d’insertion ; les dépôts suivants ont réussi. Cet incident illustre le risque de désynchronisation entre le stockage objet et la base.

### Réponses aux questions de la partie 3

**Q1. Identifiant aléatoire dans la clé**  
L’UUID réduit les collisions entre fichiers qui portent le même nom. Sans lui, deux dépôts de photo.jpg pourraient remplacer le même objet.

**Q2. Données dans PostgreSQL et MinIO**  
PostgreSQL garde l’identifiant, le nom, la clé, la taille et la date. MinIO garde le contenu binaire. Cette séparation évite de stocker de gros fichiers dans une base conçue pour les données structurées.

**Q3. Passage à Amazon S3**  
Dans Boto3, il faudrait configurer la région et utiliser l’endpoint AWS par défaut, ou un endpoint explicitement défini. En cloud, un rôle IAM est préférable à des clés statiques. Dans Compose, le service MinIO et son port seraient retirés, et la configuration de bucket et de région pointerait vers S3.

**Q4. Attente au démarrage**  
depends_on donne un ordre de démarrage, mais service_started ne garantit pas que MinIO accepte déjà les requêtes. La fonction initialiser réessaie les connexions jusqu’à ce que la base et le stockage répondent.

## Partie 4 - Secrets et arrêt

Le fichier .env a été créé dans ~/tp3, protégé par chmod 600 et ajouté à .gitignore. Les mots de passe du Compose ont été remplacés par des variables. La commande suivante a confirmé les références dans le fichier :

    grep -nE 'PASSWORD|SECRET|DATABASE_URL' docker-compose.yml

![Capture d’écran : références aux variables de secrets dans Compose](TP3_preuves/11_variables_compose.png)

La commande docker compose config a résolu les valeurs depuis .env. Après docker compose up -d, /sante a encore renvoyé base: ok et stockage: ok.

L’application a été arrêtée avec :

    docker compose down

Les volumes ont été vérifiés avec :

    docker volume ls | grep tp3

Ils étaient toujours présents.

![Capture d’écran : volumes conservés après l’arrêt](TP3_preuves/12_volumes_conserves.png)

### Réponses aux questions de la partie 4

**Q1. Rendu de docker compose config**  
Compose remplace les références par les valeurs de .env. Les secrets restent sur la VM ; .gitignore évite seulement de les suivre dans Git. Le fichier n’est pas chiffré.

**Q2. Gestionnaires de secrets cloud**  
AWS Secrets Manager, Azure Key Vault et Google Secret Manager permettent de stocker et contrôler les secrets. Les rôles d’identité évitent de mettre des clés statiques dans le code.

## Bilan

Les trois services ont fonctionné ensemble. Le réseau Compose a permis à l’API de joindre db et minio par leurs noms, tandis que PostgreSQL est resté non publié sur l’hôte. Le volume a préservé les données après down ; down -v les a effacées. L’API a séparé les métadonnées PostgreSQL des fichiers MinIO. Enfin, les secrets ont été déplacés dans .env, protégé et exclu de Git.

À la fin du TP, les conteneurs étaient arrêtés et les volumes conservés.
