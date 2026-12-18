# LAB05 — Dockerfile et registre
 
## Le site à conteneuriser
<img width="648" height="612" alt="image" src="https://github.com/user-attachments/assets/8974604f-1adf-4c7c-98f9-61cba8ddb1e3" />

---
 
## Partie 1 : Écrire le Dockerfile
Construire l'image monsite:1.0 qui sert le site avec nginx, puis la faire évoluer en version 1.1 :
<img width="632" height="397" alt="image" src="https://github.com/user-attachments/assets/47c29f16-73ce-4b98-9d99-225fead51f0c" />
<img width="656" height="617" alt="image" src="https://github.com/user-attachments/assets/89a64793-09b5-4b7b-89ec-32cc21e64316" />
<img width="646" height="561" alt="image" src="https://github.com/user-attachments/assets/fe5714cb-ca24-4156-99f8-f7df50c739ba" />
<img width="566" height="323" alt="image" src="https://github.com/user-attachments/assets/cba4ef1d-fc79-42ce-8a5c-06bac0550ef7" />
<img width="838" height="496" alt="image" src="https://github.com/user-attachments/assets/78f7cff3-8565-4623-9711-108503cf1236" />
<img width="646" height="476" alt="image" src="https://github.com/user-attachments/assets/cf2d78a6-064c-4f03-9b20-a9e54c6f9cae" />

---
 
## Partie 2 : Publier l'image dans un registre
Stocker les deux versions du site dans un registre privé et redéployer le site uniquement à partir de ce registre :
<img width="645" height="212" alt="image" src="https://github.com/user-attachments/assets/6a00a18c-a4a1-4618-9896-871fb38d3e5a" />
<img width="805" height="534" alt="image" src="https://github.com/user-attachments/assets/bfc0af9c-820c-4539-a0e7-5af3c254b31c" />
<img width="648" height="191" alt="image" src="https://github.com/user-attachments/assets/3165aa92-2eb2-4bfc-bf6b-b6aa5021a2d5" />
<img width="881" height="431" alt="image" src="https://github.com/user-attachments/assets/121bca87-8145-41b7-bd68-726a62ad308a" />
<img width="772" height="530" alt="image" src="https://github.com/user-attachments/assets/0ffe5d90-b358-48f1-ab7e-bf22832a1f1b" />
<img width="784" height="553" alt="image" src="https://github.com/user-attachments/assets/44fbd055-7a9c-4c14-9422-bce6b02cbb7b" />
<img width="704" height="294" alt="image" src="https://github.com/user-attachments/assets/96b0d8f2-ae71-4f8a-b7d4-93bf2e68b4cc" />

---
 
## Compte rendu et évaluation

### À rendre
**a. Pourquoi pas de `CMD` ?** L'image de base nginx définit déjà la commande de démarrage (`nginx -g daemon off;`, vérifiée avec `docker inspect`). Notre image l'hérite.

**b. `EXPOSE 80` et `-p 8080:80` ?** `EXPOSE 80` documente seulement le port d'écoute du conteneur. `-p 8080:80` le publie vraiment : le port 8080 de la VM mène au port 80 du conteneur.

**c. `localhost:5000/monsite:1.1` ?** `localhost:5000` = le registre, `monsite` = le dépôt (le nom de l'image), `1.1` = le tag (la version).

**d. Pourquoi un volume pour le registre ?** Le volume garde les images en dehors du conteneur. Sans volume, supprimer le conteneur `registry` supprimerait toutes les images publiées.

**e. Retour arrière de 1.1 vers 1.0 ?** On relance le conteneur avec le tag `1.0`. C'est rapide car rien n'est reconstruit : l'image 1.0 existe déjà, et les versions 1.0 et 1.1 partagent presque toutes leurs couches.


