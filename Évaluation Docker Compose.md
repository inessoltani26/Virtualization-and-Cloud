# Évaluation Docker Compose (version RHEL 9) — Node.js et MongoDB
 
## 1. Configuration du projet et application Node.js
<img width="636" height="446" alt="image" src="https://github.com/user-attachments/assets/8495aeaa-dbd6-4fd4-91f8-df9a4f00989b" />
<img width="544" height="256" alt="image" src="https://github.com/user-attachments/assets/cdbeabe8-d429-4e80-8cc3-1188a6a27b35" />

## 2. Dockerfile de l’application Node.js
<img width="652" height="586" alt="image" src="https://github.com/user-attachments/assets/77cc8d49-83e7-4439-81ea-b04f9ad41190" />
<img width="649" height="585" alt="image" src="https://github.com/user-attachments/assets/c9d8e88d-ac64-407d-8ca7-432559b7f332" />

## 3. Fichier Docker Compose
<img width="522" height="357" alt="image" src="https://github.com/user-attachments/assets/d1f8e6cc-42dc-4335-be49-dac4e2d1b30f" />

## 4. Exécution et vérification
<img width="655" height="366" alt="image" src="https://github.com/user-attachments/assets/04294584-2e88-45fb-8482-1c2c2f0295ca" />
<img width="575" height="69" alt="image" src="https://github.com/user-attachments/assets/bd1bbce8-fb44-4717-8e89-ef7f55f1bee9" />
<img width="638" height="399" alt="image" src="https://github.com/user-attachments/assets/b0c43fc1-8f53-4516-90ac-8319bde2731c" />
<img width="661" height="134" alt="image" src="https://github.com/user-attachments/assets/d445af26-0fcb-4f79-8617-eac052dc7c40" />
Les données sont conservées parce qu'elles sont dans un volume nommé (mongo-data). La commande supprime les conteneurs et le réseau, mais pas le volume.
