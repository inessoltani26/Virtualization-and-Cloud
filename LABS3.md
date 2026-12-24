# Lab 03 – Services de stockage : Amazon S3
 
## Étape 0 : Démarrer le Learner Lab
<img width="1306" height="73" alt="image" src="https://github.com/user-attachments/assets/fef70a58-172e-44d5-b108-eeeb3c77942a" />

## Étape 1 : Créer le bucket (le conteneur)
<img width="1285" height="653" alt="image" src="https://github.com/user-attachments/assets/59e97d0c-ce5d-4412-b014-dd564ac550ef" />

## Étape 2 : Uploader les fichiers du site
<img width="1300" height="650" alt="image" src="https://github.com/user-attachments/assets/92f8ba07-451c-4198-8874-74a94f6f2272" />

## Étape 3 : Autoriser la lecture publique (politique de bucket)
<img width="1855" height="988" alt="image" src="https://github.com/user-attachments/assets/7206631b-ebc7-44db-85ac-dfd4cb6fa39c" />
<img width="1285" height="530" alt="image" src="https://github.com/user-attachments/assets/cee49c00-785a-4658-ac31-beacae67b0df" />

## Étape 4 : Activer l’hébergement de site web
<img width="1293" height="648" alt="image" src="https://github.com/user-attachments/assets/54b4e764-2930-4cf4-88f9-0cc97c2a5c86" />

## Étape 5 : Activer le versioning
<img width="1295" height="646" alt="image" src="https://github.com/user-attachments/assets/328a71d7-197a-44bd-ba27-f35fdea4cd26" />

## Étape 6 : Tester

### Tester le déploiement
<img width="1289" height="546" alt="image" src="https://github.com/user-attachments/assets/7d95475a-72c9-4a1c-9fed-620d7cbd77bd" />
<img width="1309" height="696" alt="image" src="https://github.com/user-attachments/assets/2dab4003-bd28-4cac-bd73-c58d4d0ce52c" />

### Tester le versioning
<img width="1296" height="586" alt="image" src="https://github.com/user-attachments/assets/a6cd1304-2644-4073-935c-ca0d65003159" />
<img width="1304" height="547" alt="image" src="https://github.com/user-attachments/assets/87d45cd6-0457-4627-a5a0-dcd6cf18fa04" />
<img width="1305" height="651" alt="image" src="https://github.com/user-attachments/assets/86dac8a6-bae9-403f-a2bb-0e444a22bbbb" />
<img width="1294" height="632" alt="image" src="https://github.com/user-attachments/assets/982a2291-3b5a-4107-bf15-6de9ecbde4c4" />
<img width="1298" height="576" alt="image" src="https://github.com/user-attachments/assets/ce053bdf-a6f0-4e26-a7fd-6a6ffc81f277" />
<img width="1301" height="514" alt="image" src="https://github.com/user-attachments/assets/587576c3-ded5-410e-becb-5389808daa9f" />

### Tester le blocage de l’accès public
<img width="1297" height="655" alt="image" src="https://github.com/user-attachments/assets/fad8babc-1c38-423e-9e63-7693fd5b9541" />
<img width="1308" height="680" alt="image" src="https://github.com/user-attachments/assets/ef77cb60-2a18-425a-a083-ed4ed67d812e" />

### Nettoyage
<img width="1298" height="645" alt="image" src="https://github.com/user-attachments/assets/ab0f8a44-ed16-4dfa-8832-b5148791ae86" />
<img width="1296" height="543" alt="image" src="https://github.com/user-attachments/assets/80b3868e-a2a4-4f7e-83d2-ff7558f38073" />
<img width="1300" height="622" alt="image" src="https://github.com/user-attachments/assets/cc293f08-dabb-4b25-a748-4fadab58eed7" />

### Questions
1. Parce que les objets sont privés par défaut. On n'a pas encore ajouté de règle qui autorise la lecture.
2. Effect : on autorise (Allow). Principal : qui, ici tout le monde (). Action : ce qu'on peut faire, ici lire (GetObject). Resource : sur quoi, ici mon bucket. Il se termine par / et pas seulement / parce que * veut dire tous les fichiers du bucket. Avec / seul, on ne désigne aucun fichier.
3. Sans Show versions, le fichier n'est pas vraiment supprimé, S3 ajoute un delete marker, donc on peut le récupérer. Si on supprime une version précise, elle est supprimée définitivement. C'est la première qui est réversible.
4. Parce que Block public access est plus fort que la politique. La politique est toujours là mais elle est bloquée.
