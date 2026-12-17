# LAB04 — Création d'images Docker (`docker build` et `docker commit`)

**Prérequis :**
<img width="650" height="556" alt="image" src="https://github.com/user-attachments/assets/6549d8ed-63f0-4f5a-a63b-a14ff3f17895" />
<img width="645" height="439" alt="image" src="https://github.com/user-attachments/assets/3441d5fa-7cac-4863-b09e-ad896773733d" />

**Préparation du code source :**
<img width="493" height="378" alt="image" src="https://github.com/user-attachments/assets/19145783-6a8a-45b5-98d4-4fa88600e09c" />

---

## Partie 1 — Image depuis Ubuntu avec `docker build` (version1)
<img width="515" height="237" alt="image" src="https://github.com/user-attachments/assets/0143c3d8-f3df-43eb-aa9c-d3650586607e" />
<img width="654" height="559" alt="image" src="https://github.com/user-attachments/assets/e338dc78-432d-473c-851a-2367b305dc0a" />
<img width="650" height="363" alt="image" src="https://github.com/user-attachments/assets/5df37e96-d600-40f7-81fe-f21d0625d110" />
<img width="650" height="395" alt="image" src="https://github.com/user-attachments/assets/120e9873-d5b0-4692-a4c4-6c9fd87ccf3b" />

5.Le 1er build a duré 102,6 s, le 2ᵉ seulement 1,6 s. Les lignes `CACHED` montrent que Docker réutilise les couches déjà construites, car le `Dockerfile` et `hello.c` n'ont pas changé. Rien n'est réinstallé ni recompilé.

**Réponses**
1. Même RUN : pour que la liste des paquets soit toujours à jour. Avec deux RUN séparés, Docker garde l'ancienne liste en cache : si on ajoute un paquet plus tard, l'installation peut échouer ou prendre une vieille version.
2. `libc6-dev` : il contient `stdio.h`, et `gcc` seul ne l'installe pas.
3. `ubuntu:24.04` : version fixe, donc build identique à chaque fois (`ubuntu` = `latest`, qui change dans le temps).
 
---

## Partie 2 — Image minimale `scratch` par `build multi-étapes` (version2)
<img width="651" height="259" alt="image" src="https://github.com/user-attachments/assets/fea102a6-88d5-45bd-873d-4c2019f00dcc" />
<img width="654" height="445" alt="image" src="https://github.com/user-attachments/assets/e1234962-7c02-4417-ada6-696483c6c6e9" />
<img width="650" height="120" alt="image" src="https://github.com/user-attachments/assets/fdf02322-a865-4d60-a267-25a4d8280e65" />

3.Expérience sans `-static` : 
<img width="566" height="215" alt="image" src="https://github.com/user-attachments/assets/fca3d720-dd04-414e-9047-25d459b40158" />
<img width="659" height="453" alt="image" src="https://github.com/user-attachments/assets/365a5a63-efdf-47a5-9c82-d68c9a649090" />
Sans `-static` → erreur `exec /hello: no such file or directory`
<img width="541" height="241" alt="image" src="https://github.com/user-attachments/assets/028ebe64-62f9-4f20-9c85-f4828ac80dbc" />

4.Essaie d'ouvrir un shell :
<img width="648" height="149" alt="image" src="https://github.com/user-attachments/assets/06ec9326-f3a4-462e-8575-c2a31af4bbc5" />
`docker run --rm -it hello:version2 sh` → erreur `"sh": executable file not found in $PATH` : scratch est vide, il n'y a pas de shell.

5.Voir le contenu sans entrer :
<img width="588" height="380" alt="image" src="https://github.com/user-attachments/assets/35f771d6-00be-43d2-ad62-c0322df823c7" />

**Réponses**
1. Taille : version2 est bien plus petite : elle ne contient que le programme, sans Ubuntu ni gcc.
2. Erreur sans `-static` : le programme cherche des bibliothèques qui n'existent pas dans `scratch` (vide).
3. gcc dans l'image finale ? Non : il est seulement dans l'étape 1. `docker history hello:version2` ne montre que `COPY` et `CMD`.
4. Sécurité : sans shell, un attaquant ne peut presque rien faire.
 
---

## Partie 3 — Image depuis un conteneur avec `docker commit` (version3)
<img width="656" height="618" alt="image" src="https://github.com/user-attachments/assets/d37532e0-79e5-406a-a629-9ec81260488d" />
<img width="641" height="310" alt="image" src="https://github.com/user-attachments/assets/85f8d796-3d41-44e6-bc1c-bb032efcec15" />
<img width="908" height="336" alt="image" src="https://github.com/user-attachments/assets/58a9e952-0311-476d-97b8-3b3343ba7378" />
<img width="914" height="530" alt="image" src="https://github.com/user-attachments/assets/f62a3ac4-c20c-44f4-a3fd-d5be77abc6dd" />
**Version1 (build) :** `docker history` montre chaque étape du Dockerfile (apt, COPY, gcc, CMD). On sait comment l'image a été faite.
**Version3 (commit) :** une seule couche ajoutée, dont la commande est seulement `bash` (celle qui a lancé le conteneur). On ne voit pas les commandes tapées.

### Comparaison des trois images

| Image | Méthode | Image de base | Taille relevée | Reproductible à l'identique ? |
|---|---|---|---|---|
| hello:version1 | docker build | ubuntu:24.04 | 379 Mo | Oui |
| hello:version2 | docker build multi-étapes | scratch | 108 ko | Oui |
| hello:version3 | docker commit | ubuntu:24.04 | 506 Mo | Non |

**Réponses**
1. version3 plus lourde : gcc est installé avec ses paquets recommandés et les fichiers `apt` ne sont pas nettoyés.
2. Non : `docker history` n'affiche pas les commandes tapées dans le conteneur. Maintenance difficile : on ne sait pas comment l'image a été faite.
3. Le **Dockerfile** : il suffit de changer `FROM ubuntu:24.04` et de relancer `docker build`.

---

## Partie 4 — Publier l'image
 
### 4.1 Dans un registre local (sans compte)
<img width="645" height="403" alt="image" src="https://github.com/user-attachments/assets/bc12aa7c-ddd9-4c2e-88f0-5e3f7fe79a45" />
<img width="645" height="290" alt="image" src="https://github.com/user-attachments/assets/01cf28e1-986f-4ed2-8cc7-6d20e7cc3e34" />

### 4.2 Sur Docker Hub (optionnel, compte nécessaire)
<img width="651" height="473" alt="image" src="https://github.com/user-attachments/assets/7dd10d3b-075b-4ace-9785-97a16da6e25e" />
<img width="1272" height="580" alt="image" src="https://github.com/user-attachments/assets/6e613a55-2262-4cb1-9de4-5ceab6d3c7ab" />

**Réponse :** dans `localhost:5000/hello:2.0` → registre = `localhost:5000`, dépôt = `hello`, tag = `2.0`. `docker push hello:2.0` ne suffit pas : sans adresse de registre, Docker envoie l'image vers Docker Hub par défaut. Il faut donc écrire l'adresse du registre dans le nom (avec `docker tag`).
 
---

## Partie 5 — Conteneuriser une application Python
 <img width="592" height="149" alt="image" src="https://github.com/user-attachments/assets/635f29e3-0c9e-4536-954e-7990b2700378" />
<img width="515" height="173" alt="image" src="https://github.com/user-attachments/assets/b0466a4b-2183-44d8-a1a2-6b83d4239499" />
<img width="712" height="563" alt="image" src="https://github.com/user-attachments/assets/edcd0e67-4f99-448d-8534-18d8075bc249" />

4.Modifier en `FROM python:3.12` :
<img width="695" height="637" alt="image" src="https://github.com/user-attachments/assets/d6d9f94c-043a-444e-875c-976785a89e30" />
<img width="655" height="333" alt="image" src="https://github.com/user-attachments/assets/93b60fbb-3ef3-413a-8cce-0527133333fc" />
`python-hello:slim` fait 174 Mo et `python-hello:full` fait 1,61 Go. L'image complète est beaucoup plus grosse car elle contient en plus gcc, des compilateurs et des outils de développement.

<img width="654" height="137" alt="image" src="https://github.com/user-attachments/assets/bff53aee-1a4c-47cb-9c78-c8fe5ca1473c" />

**Réponses**
1. Écart de taille : `slim` = 174 Mo et `full` = 1,61 Go, soit environ 9 fois plus. L'image complète contient en plus gcc, des compilateurs, des outils de développement et des bibliothèques.
2. Le `CMD` du Dockerfile est **remplacé** par la commande donnée à `docker run`.
3. **En 2025 :** la version 3.9 était encore supportée. **Aujourd'hui :** elle est en fin de vie (plus de mises à jour de sécurité), donc risquée à utiliser. On prend une version supportée comme 3.12.
 
---

## Questions de compte rendu
 
1. Classement du plus petit au plus grand
- version2 (108 ko) : contient seulement le programme, sans Ubuntu ni gcc.
- version1 (379 Mo) : Ubuntu + gcc, sans fichiers inutiles.
- version3 (506 Mo) : Ubuntu + gcc avec paquets recommandés et fichiers apt non nettoyés.
Écarts : version2 → version1 = environ 379 Mo (Ubuntu + gcc). version1 → version3 = 127 Mo de plus (paquets recommandés et fichiers apt non nettoyés).
2. Deux raisons de préférer un Dockerfile à `docker commit`
- Il est reproductible : on sait exactement comment l'image est faite.
- Il se partage et se versionne dans Git, donc toute l'équipe peut le lire et le modifier.
3. Quand docker commit reste utile : Pour le dépannage et l'exploration : sauvegarder l'état d'un conteneur pour l'analyser.
4. Rôle du point `.` dans `docker build` : C'est le contexte de construction : le dossier envoyé à Docker, où `COPY` cherche les fichiers. Depuis le répertoire personnel, Docker enverrait tout le dossier (lent) et ne trouverait pas `hello.c`.
5. Apport du build multi-étapes
- Pas besoin d'installer gcc sur la VM (tout se fait dans des conteneurs).
- L'image finale est minuscule et plus sûre (sans compilateur ni shell).
6. Nettoyage :
<img width="517" height="264" alt="image" src="https://github.com/user-attachments/assets/789d2e7a-e7cb-4cbb-a9b7-d4af1d3a6a67" />
Espace libéré : 0B
