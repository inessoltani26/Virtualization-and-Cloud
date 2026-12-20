# LAB06 (version RHEL 9) — Conteneurisation d’une pile LAMP avec Docker Compose
 
## Partie 1 : préparer les images
<img width="374" height="182" alt="image" src="https://github.com/user-attachments/assets/9e5f4c9e-d4a3-4c3a-90f0-f4827b0964c6" />

### 1.1. Image de l’application web
<img width="690" height="601" alt="image" src="https://github.com/user-attachments/assets/4db7bf7f-3c2e-45a0-884e-7c67927a2b2c" />
<img width="656" height="612" alt="image" src="https://github.com/user-attachments/assets/dc33d992-b5f0-4170-87ce-e34326d2f758" />
<img width="679" height="454" alt="image" src="https://github.com/user-attachments/assets/e6e7cb78-04cc-4b1d-9d07-e86d51e3ada7" />

### 1.2. Image de la base de données
<img width="650" height="586" alt="image" src="https://github.com/user-attachments/assets/f20763a8-a8d6-4707-9f8c-b200ee3f595e" />
<img width="648" height="583" alt="image" src="https://github.com/user-attachments/assets/0a4d4dae-aa8b-4963-8579-9b03727f52dd" />

## Partie 2 : déploiement sans Docker Compose

### 2.1. Le nom d’hôte de la base
<img width="485" height="99" alt="image" src="https://github.com/user-attachments/assets/dea4d77a-4c8a-48bd-94d2-ba3a4629e280" />

### 2.2. Réseau et volume
<img width="627" height="333" alt="image" src="https://github.com/user-attachments/assets/46149f3a-c6e7-4c49-a249-31e90fd4c882" />

### 2.3. Conteneur base de données
<img width="655" height="597" alt="image" src="https://github.com/user-attachments/assets/63499abd-5da9-4a52-ac2b-16b0a57efc29" />
<img width="650" height="584" alt="image" src="https://github.com/user-attachments/assets/39599850-b5f0-46fa-b58f-269431d4ab2a" />

### 2.4. Conteneur application web
<img width="660" height="429" alt="image" src="https://github.com/user-attachments/assets/60ed3b84-15b2-417d-abf8-6d56369bf96e" />

## Partie 3 : déploiement avec Docker Compose
### 3.1. Vérifier Docker Compose
<img width="419" height="77" alt="image" src="https://github.com/user-attachments/assets/ca28a0af-1c90-42f7-98b2-40f0bdbb0b1b" />

### 3.2. Le fichier compose.yaml
<img width="571" height="464" alt="image" src="https://github.com/user-attachments/assets/6815be0c-3d06-4a42-8e14-c7ac4d3f50cc" />

### 3.3. Déploiement
<img width="645" height="569" alt="image" src="https://github.com/user-attachments/assets/434e44f3-bbb4-4232-b74c-61ac34279c3a" />
<img width="652" height="700" alt="image" src="https://github.com/user-attachments/assets/7132ab35-e345-4a00-836b-9b01f68239b2" />
<img width="635" height="649" alt="image" src="https://github.com/user-attachments/assets/c921474f-ab3f-426e-994b-07a2cf72cc19" />
<img width="653" height="216" alt="image" src="https://github.com/user-attachments/assets/1862ba34-ca17-4a1a-b530-e6d3bfc1f12f" />
Avec `docker compose down -v`, le volume est supprimé en plus des conteneurs et du réseau. On perd donc les données de MySQL, et l'article « Lord of the Flies » disparaîtrait.

## Partie 4 : gestion de la base de données
### 4.1. Accès au conteneur MySQL
<img width="1279" height="595" alt="image" src="https://github.com/user-attachments/assets/c9d450f6-c002-407d-83a2-8899eb18068a" />
<img width="1285" height="191" alt="image" src="https://github.com/user-attachments/assets/241f9ac2-9d19-4264-93f3-bd7184d368ea" />

### 4.2. phpMyAdmin dans un conteneur
<img width="649" height="590" alt="image" src="https://github.com/user-attachments/assets/49ad1ee5-d5d2-4be3-b820-18449f5da89e" />
<img width="651" height="352" alt="image" src="https://github.com/user-attachments/assets/47e3655e-e171-46ff-a6c6-c5b656cc038e" />
<img width="649" height="698" alt="image" src="https://github.com/user-attachments/assets/54966591-874a-4aa0-acac-a59b3244a282" />
<img width="1304" height="700" alt="image" src="https://github.com/user-attachments/assets/27074c02-2fe0-484d-a9d1-9acc6fef8bad" />
<img width="438" height="103" alt="image" src="https://github.com/user-attachments/assets/699a4d7d-eb75-42f9-9d99-6e73410b488e" />

### 4.3. Question
<img width="656" height="586" alt="image" src="https://github.com/user-attachments/assets/bf3bd03f-7a74-41b3-a364-707801bdeba2" />
<img width="648" height="584" alt="image" src="https://github.com/user-attachments/assets/685ac927-32b1-4d61-b820-fc700fabfe2d" />
<img width="1306" height="700" alt="image" src="https://github.com/user-attachments/assets/0bc4eeb3-23c7-4099-b5fa-ab1d22d8624d" />

## Questions de compte rendu

1. Sans Compose : `docker network create lamp-net`, `docker volume create db-volume`, `docker run` pour MySQL, `docker run` pour le web.
Avec Compose, ces 4 commandes disparaissent : `docker compose up -d` fait tout.

2. Les conteneurs sont sur le même réseau. Docker transforme le nom `mysql_container` en adresse IP.

3. `down` ne supprime pas le volume, donc les données restent. Avec `-v`, le volume est supprimé et les données sont perdues.

4. Il s'exécute seulement si le dossier de données est vide, donc au premier démarrage.

5. Le healthcheck vérifie que MySQL est prêt. `service_healthy` fait attendre le web jusque-là. Sans eux, le web peut démarrer trop tôt et avoir une erreur de connexion.

6. Avec `docker run`, il faut donner le réseau. Dans `compose.yaml`, tous les services partagent le même réseau automatiquement.

7. Le Dockerfile construit une image.
Le fichier Compose lance plusieurs conteneurs ensemble.
Le Dockerfile fabrique, Compose fait fonctionner.

8. Nettoyage
<img width="655" height="332" alt="image" src="https://github.com/user-attachments/assets/f6782f58-eaef-4a5e-92c2-6c65a0d2b1f2" />
