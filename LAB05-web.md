# LAB05 (version RHEL 9) — Création et déploiement d’une image
Docker pour une application web
 
## Partie 1 : application web avec Apache (httpd) sur la VM

### 1.1. Installation du serveur Apache
<img width="771" height="594" alt="image" src="https://github.com/user-attachments/assets/cecd6aa2-7624-4554-91b4-19622db6e2e6" />
<img width="777" height="592" alt="image" src="https://github.com/user-attachments/assets/7b2a0ea8-bb83-418d-8846-de9f244d4937" />
<img width="942" height="594" alt="image" src="https://github.com/user-attachments/assets/be1286bb-6945-402a-8cd6-fbfe568234e0" />
<img width="751" height="602" alt="image" src="https://github.com/user-attachments/assets/adddb530-b7d2-4804-a21b-f95ab3828e2c" />
<img width="679" height="603" alt="image" src="https://github.com/user-attachments/assets/cd945cb3-f84c-4192-a7b9-6ace1caf915c" />

### 1.2. Création de l'application
<img width="630" height="498" alt="image" src="https://github.com/user-attachments/assets/8034c2f9-a6b3-47e7-a82a-8ac29a698af5" />

### 1.3. Arrêt du service avant la partie Docker
<img width="1298" height="299" alt="image" src="https://github.com/user-attachments/assets/2b1da24f-c40a-4472-b36f-a23e77471b65" />

---
 
## Partie 2 : Image Docker Apache sur base Red Hat UBI 9

### 2.1. Préparation
<img width="596" height="158" alt="image" src="https://github.com/user-attachments/assets/055ccc0c-ee29-4283-a348-b2b91ea6130c" />

### 2.2. Version 1 : Apache lancé en arrière-plan
<img width="704" height="587" alt="image" src="https://github.com/user-attachments/assets/2db3b137-2362-4a5e-8e74-fc434aa6b075" />
<img width="1294" height="586" alt="image" src="https://github.com/user-attachments/assets/5051d752-5124-4865-a471-6593d30c2470" />
<img width="1305" height="364" alt="image" src="https://github.com/user-attachments/assets/7a8cb799-094e-4493-bbd7-9d88d342aa6d" />
- `docker ps` : non, le conteneur n'apparaît pas. Cette commande montre seulement les conteneurs en marche.
- `docker ps -a` : il apparaît avec l'état Exited (0), c'est-à-dire arrêté, sans erreur.
`httpd -k start` lance Apache en arrière-plan et la commande se termine tout de suite. Quand sa commande principale se termine, le conteneur s'arrête.

### 2.3. Version 2 : Apache au premier plan
<img width="438" height="210" alt="image" src="https://github.com/user-attachments/assets/e48455f9-f700-48ea-a88a-9ef787e3d437" />
<img width="648" height="480" alt="image" src="https://github.com/user-attachments/assets/e8888959-4c53-4ada-8778-322a191f3fb3" />
<img width="636" height="122" alt="image" src="https://github.com/user-attachments/assets/9ca0aee4-0066-44e4-9e2b-c1042ae42db5" />

### 2.3. Version 3 : suppression de l’avertissement
<img width="644" height="548" alt="image" src="https://github.com/user-attachments/assets/11048103-c550-444e-8691-2fcdb55c00d5" />
<img width="655" height="259" alt="image" src="https://github.com/user-attachments/assets/09e9f532-c9f8-4ee3-881a-65de926d2550" />

---
 
## Partie 3 : accès à l’application

### 3.1. Par l’adresse IP du conteneur
<img width="657" height="206" alt="image" src="https://github.com/user-attachments/assets/ce61d941-8b32-4d3f-85ae-676f147f342f" />
L'adresse `172.17.0.4` est une adresse privée, qui n'existe que dans le réseau interne de Docker, à l'intérieur de la VM. Elle fonctionne depuis la VM, mais pas depuis l'extérieur.

### 3.2. Méthode 1 : publication de port (-p)
<img width="654" height="141" alt="image" src="https://github.com/user-attachments/assets/2b30995f-9514-4d98-94dc-bc6c92d5f0f9" />
<img width="648" height="123" alt="image" src="https://github.com/user-attachments/assets/ccd2d57e-4f4a-47ee-801e-a4cb230b4a7f" />
<img width="679" height="510" alt="image" src="https://github.com/user-attachments/assets/caeb60be-fb98-40bf-970b-dbc59da468c8" />
<img width="646" height="296" alt="image" src="https://github.com/user-attachments/assets/84fe44fe-a0ba-404b-b95d-2ec3eb683814" />

### 3.3. Méthode 2 : réseau de l’hôte (--network host)
<img width="656" height="177" alt="image" src="https://github.com/user-attachments/assets/a7970b8d-db72-4008-998f-d3b6819d47d3" />

---
 
## Partie 4 : application Flask dans Docker

### Étape 1 : créer l’application






