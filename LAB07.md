# LAB07 : Amazon Elastic Compute Cloud (EC2)
 
## Partie 1 : Déploiement d’un serveur web Apache sur AWS EC2 sous Linux
<img width="1306" height="741" alt="image" src="https://github.com/user-attachments/assets/b3c73c35-8336-407a-8b33-eebede08afff" />

### 1.1. Création d'une instance EC2 Linux

#### Étape 1 : Ajout des balises (tags)
<img width="630" height="263" alt="image" src="https://github.com/user-attachments/assets/5ab91a2f-67f2-4e4d-8c85-4f405c19c3d7" />

#### Étape 2 : Choix de l'AMI (Amazon Machine Image)
<img width="631" height="429" alt="image" src="https://github.com/user-attachments/assets/9c3eea57-5257-458f-b9bb-d591aa40e407" />

#### Étape 3 : Choix du type d'instance
<img width="617" height="179" alt="image" src="https://github.com/user-attachments/assets/2dee68ac-f7df-4c28-838c-c33b584d6245" />

#### Étape 4 : Configuration de la paire de clés de sécurité
<img width="652" height="500" alt="image" src="https://github.com/user-attachments/assets/465ed185-cf09-4499-a262-1ea0f102682a" />

#### Étape 5 : Configuration du groupe de sécurité
<img width="623" height="500" alt="image" src="https://github.com/user-attachments/assets/36e69a74-78c4-45db-a172-d36f08d0cf1d" />

#### Étape 6 : Configuration du stockage
<img width="628" height="125" alt="image" src="https://github.com/user-attachments/assets/053244b8-82fc-43b9-becc-f7c799216127" />

#### Étape 7 : Vérification
<img width="1286" height="286" alt="image" src="https://github.com/user-attachments/assets/8090e769-f21a-4a9a-8747-61394683a626" />

### 1.2. Connexion à l'instance Linux
<img width="643" height="533" alt="image" src="https://github.com/user-attachments/assets/6f0b0d26-7e60-409d-818b-0bfeec552e2b" />
<img width="640" height="413" alt="image" src="https://github.com/user-attachments/assets/fe03f99f-fd5a-4a8c-ac4a-81829da8da33" />

### 1.3. Installation du serveur web Apache
<img width="1307" height="572" alt="image" src="https://github.com/user-attachments/assets/a4019e41-3de2-4822-93c3-15364f2f8118" />
<img width="1307" height="588" alt="image" src="https://github.com/user-attachments/assets/77703c80-a587-407d-b048-385b0779bef7" />
<img width="1312" height="590" alt="image" src="https://github.com/user-attachments/assets/72e05871-9f9b-4fe6-8d51-408e6656c09b" />
<img width="1309" height="592" alt="image" src="https://github.com/user-attachments/assets/d604b539-7021-4f4b-b2c1-9e4dcad2294f" />
Non, je n'ai pas pu afficher le message. Le port 80 (HTTP) n'est pas ouvert dans le groupe de sécurité.
Solution : ajouter une règle HTTP (port 80) dans le groupe de sécurité.
<img width="650" height="700" alt="image" src="https://github.com/user-attachments/assets/d6068c32-909d-4f26-9514-c8533ca78484" />

### 1.4. Automatisation via les User Data de l’instance
<img width="631" height="528" alt="image" src="https://github.com/user-attachments/assets/f1c5b513-4326-46bf-a471-acc108a6e0ba" />
<img width="645" height="492" alt="image" src="https://github.com/user-attachments/assets/20a583dd-db5b-4a10-95f2-1bb1acb793b6" />

### 1.6. Adressage IP des instances Amazon EC2
<img width="1279" height="167" alt="image" src="https://github.com/user-attachments/assets/b2d52eb4-d220-44e2-a6ea-7aade105f20a" />


## Partie 2 : Déploiement d’un serveur web IIS sur AWS EC2 avec Windows Server

### 2.1. Connexion à l'instance Windows
<img width="638" height="554" alt="image" src="https://github.com/user-attachments/assets/c1fd176a-bf94-4508-a99a-e9e89ac9493d" />

### 2.2. Connexion à l'instance Windows
<img width="646" height="422" alt="image" src="https://github.com/user-attachments/assets/833b77f6-f854-4fe7-8204-ddcb2c27a7b7" />
Pour me connecter à l'instance Windows, j'ai utilisé le client RDP Remmina sur mon PC Ubuntu, avec l'utilisateur Administrator et le mot de passe déchiffré avec la clé awskey.pem.
<img width="857" height="535" alt="image" src="https://github.com/user-attachments/assets/f7f0ff34-a437-42b6-8061-56212ad807ab" />

### 2.3. Installation et configuration d’IIS
<img width="1306" height="741" alt="image" src="https://github.com/user-attachments/assets/fd418518-6df4-4fc5-a927-481455b48cb5" />
<img width="1306" height="741" alt="image" src="https://github.com/user-attachments/assets/67fbec4c-597a-45af-9337-10c0ff6f5104" />

### 2.4. Tester l’accès depuis Internet
<img width="1304" height="659" alt="image" src="https://github.com/user-attachments/assets/4b2543dd-396a-4fa9-b7fd-6de2e94073bc" />

### 2.5. Personnalisation de la page d’accueil IIS (Optionnel)
<img width="1261" height="627" alt="image" src="https://github.com/user-attachments/assets/b3a0b399-a815-4496-bcad-b727931734f0" />
<img width="635" height="347" alt="image" src="https://github.com/user-attachments/assets/526e1b84-d07d-4c15-a896-bb0faeb641d8" />







