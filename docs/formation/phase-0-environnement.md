# Formation, phase 0 : préparer son poste de data engineer

**Durée estimée :** 2 à 3 heures (déjà bien entamée)
**Niveau requis :** aucun
**À la fin de cette phase, tu sauras :** installer un environnement de développement data, utiliser un terminal, Git, un environnement virtuel Python et Docker.

Comment lire ce guide : fais les étapes **dans l'ordre**, sans en sauter. Chaque étape se termine par un **point de contrôle**. Si le contrôle ne donne pas le résultat attendu, ne passe pas à la suite : note l'erreur et demande de l'aide.

---

## Étape 0.1 : comprendre le terminal

### Pourquoi
Un data engineer passe une grande partie de son temps dans un terminal. C'est une fenêtre où l'on tape des commandes au lieu de cliquer. C'est plus rapide, ça se répète à l'identique et ça s'automatise (Airflow ne fait rien d'autre que lancer des commandes à ta place).

### Ce qu'il faut savoir
- Sous Windows, on utilise **PowerShell**. On l'ouvre avec le menu Démarrer : tape « Terminal ».
- Le texte avant le curseur (`PS C:\Users\roderick>`) indique **le dossier où tu te trouves**. Toutes les commandes s'exécutent dans ce dossier.
- Certaines installations demandent un terminal **administrateur** : clic droit sur le menu Démarrer, puis **Terminal (administrateur)**.

### Les 6 commandes de base
| Commande | Effet | Exemple |
| --- | --- | --- |
| `pwd` | Affiche le dossier courant | `pwd` |
| `dir` | Liste le contenu du dossier | `dir` |
| `cd <dossier>` | Entre dans un dossier | `cd projets` |
| `cd ..` | Remonte d'un niveau | `cd ..` |
| `mkdir <nom>` | Crée un dossier | `mkdir projets` |
| `cls` | Efface l'écran | `cls` |

Astuce : la touche **Tab** complète automatiquement les noms de dossiers. La **flèche du haut** rappelle la commande précédente.

### Point de contrôle
Tape `pwd`. Tu dois voir `C:\Users\roderick`.

---

## Étape 0.2 : vérifier les outils installés

### Pourquoi
Avant de construire, on vérifie que chaque outil répond. C'est un réflexe à garder : en entreprise, la première chose à faire sur une nouvelle machine.

### À faire
Ouvre un **nouveau** terminal (pas un terminal déjà ouvert avant les installations) et tape une par une :
```powershell
git --version
py -3.12 --version
code --version
docker --version
```

### Point de contrôle
Chaque commande affiche un numéro de version. Si l'une affiche « n'est pas reconnu », l'outil n'est pas installé ou le terminal a été ouvert avant l'installation. Réinstalle avec winget :
```powershell
winget install --id Git.Git -e
winget install --id Python.Python.3.12 -e
winget install --id Microsoft.VisualStudioCode -e
winget install --id Docker.DockerDesktop -e
```

---

## Étape 0.3 : valider Docker

### Pourquoi
Docker fera tourner nos serveurs (PostgreSQL, Airflow...) à partir de la phase 3. On vérifie maintenant qu'il marche, pour ne pas découvrir un problème plus tard.

### À faire
1. Ouvre **Docker Desktop** depuis le menu Démarrer.
2. Attends que la barre en bas à gauche affiche **Engine running** (voyant vert).
3. Dans le terminal :
```powershell
docker run hello-world
```

### Ce qui se passe
Docker cherche l'image `hello-world` sur ton PC, ne la trouve pas, la télécharge depuis Docker Hub, crée un conteneur à partir d'elle et le lance. Le conteneur affiche un message puis s'arrête.

- **Image** = le modèle (comme un fichier d'installation figé).
- **Conteneur** = une copie de l'image en train de tourner. On peut en lancer plusieurs à partir de la même image.

### Point de contrôle
Tu vois `Hello from Docker!`. Coche la ligne Docker dans `ROADMAP.md`.

---

## Étape 0.4 : installer DBeaver et les extensions VS Code

### À faire
```powershell
winget search dbeaver
```
Repère l'ID de **DBeaver Community** dans le tableau, puis :
```powershell
winget install --id DBeaver.DBeaver.Community -e
```
(Remplace l'ID si celui affiché est différent.)

Extensions VS Code :
```powershell
code --install-extension ms-python.python
code --install-extension ms-toolsai.jupyter
```

### Point de contrôle
DBeaver apparaît dans le menu Démarrer. Dans VS Code, **Ctrl + Maj + X** montre Python et Jupyter dans la liste des extensions installées.

---

## Étape 0.5 : connecter Git à GitHub en SSH

### Pourquoi
Git enregistre l'historique de ton code sur ton PC. GitHub l'héberge en ligne. Pour envoyer ton code sans taper de mot de passe, on utilise une **clé SSH** : une paire de fichiers dont l'un (privé) reste sur ton PC et l'autre (public) est donné à GitHub.

### À faire
1. Présente-toi à Git (une seule fois sur le PC) :
```powershell
git config --global user.name "Roderick Tchinde"
git config --global user.email "tchinderoderick2006@gmail.com"
```
2. Génère la clé (appuie sur Entrée à chaque question) :
```powershell
ssh-keygen -t ed25519 -C "tchinderoderick2006@gmail.com"
```
3. Démarre l'agent SSH, dans un terminal **administrateur** :
```powershell
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
```
4. Dans un terminal normal :
```powershell
ssh-add $env:USERPROFILE\.ssh\id_ed25519
git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | Set-Clipboard
```
5. Sur GitHub : photo en haut à droite, **Settings**, **SSH and GPG keys**, **New SSH key**. Colle et valide.

### Point de contrôle
```powershell
ssh -T git@github.com
```
Tu dois voir `Hi roderick-darell! You've successfully authenticated`.

---

## Étape 0.6 : créer et cloner le dépôt

### Pourquoi
Le dépôt est le dossier du projet suivi par Git. **Cloner**, c'est en faire une copie sur ton PC reliée à GitHub.

### À faire
1. Sur GitHub, bouton **New** (nouveau dépôt) :
   - Repository name : `olist-data-platform`
   - Public
   - Coche **Add a README file**
   - .gitignore template : **Python**
   - Clique **Create repository**
2. Dans le terminal :
```powershell
cd C:\Users\roderick
mkdir projets
cd projets
git clone git@github.com:roderick-darell/olist-data-platform.git
cd olist-data-platform
dir
```

### Point de contrôle
`dir` affiche `README.md` et `.gitignore`. Ton terminal indique `C:\Users\roderick\projets\olist-data-platform`.

---

## Étape 0.7 : ajouter les fichiers de base

### À faire
1. Dézippe `olist-data-platform-fichiers.zip` **dans** le dossier `olist-data-platform` (remplace README et .gitignore).
2. Vérifie :
```powershell
dir
dir docs
```

### Point de contrôle
Tu vois `README.md`, `.gitignore`, `requirements.txt`, `.env.example`, `MEMO.md` et un dossier `docs` contenant `journal.md`, `ROADMAP.md`, `decisions.md`, `business_questions.md`, `data_dictionary.md` et `formation`.

Remarque : dans l'explorateur Windows, les fichiers commençant par un point (`.gitignore`, `.env.example`) peuvent être cachés. `dir -Force` les affiche tous.

---

## Étape 0.8 : créer l'environnement virtuel

### Pourquoi
Chaque projet a ses propres librairies et versions. L'environnement virtuel est une boîte à outils Python propre au projet, rangée dans le dossier `.venv`.

### À faire
Toujours dans `olist-data-platform` :
```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```
- `Set-ExecutionPolicy` : autorise les scripts locaux (une seule fois sur le PC).
- `py -3.12 -m venv .venv` : crée l'environnement avec Python 3.12.
- `Activate.ps1` : l'active pour ce terminal.
- `python -m pip` : on passe par `python` car Windows bloque `pip.exe`.
- `-r requirements.txt` : installe toutes les librairies listées dans le fichier.

### Point de contrôle
```powershell
python -c "import pandas, pyarrow; print('pandas', pandas.__version__)"
```
Tu vois `pandas` suivi d'un numéro de version, et `(.venv)` au début de la ligne.

### Lier VS Code à l'environnement
```powershell
code .
```
(Le point veut dire « le dossier courant ».) Dans VS Code : **Ctrl + Maj + P**, tape `Python: Select Interpreter`, choisis celui qui contient `.venv`.

---

## Étape 0.9 : premier commit

### Pourquoi
Un commit est une photo de ton projet à un instant donné, avec un message qui dit ce qui a changé. On commite souvent, par petites étapes.

### À faire
```powershell
git status
```
Lis la liste : ce sont les fichiers nouveaux ou modifiés. **Vérifie que `MEMO.md` et `.venv` n'y sont pas** (le `.gitignore` les exclut).
```powershell
git add .
git commit -m "chore: fichiers de base, journal et feuille de route"
git push
```
- `git add .` : prépare tous les changements pour le commit.
- `git commit -m "..."` : prend la photo avec son message.
- `git push` : envoie les commits sur GitHub.

### Point de contrôle
Rafraîchis la page du dépôt sur GitHub : tes fichiers y sont, avec ton message de commit.

---

## Fin de la phase 0

- [ ] Toutes les cases de la phase 0 sont cochées dans `ROADMAP.md`
- [ ] Une entrée écrite dans `docs/journal.md`
- [ ] Je sais répondre à l'oral, sans notes :
  1. **Pourquoi un environnement virtuel ?** Pour isoler les librairies et leurs versions par projet, et pour que le projet soit reproductible avec `requirements.txt`.
  2. **Pourquoi ne pas commiter les données ?** Elles sont lourdes, Git n'est pas fait pour ça, elles peuvent être confidentielles, et on doit pouvoir les retélécharger ou les régénérer.
  3. **Image ou conteneur Docker ?** L'image est le modèle figé ; le conteneur est une instance de cette image qui tourne.

Suite : `phase-1-exploration.md`.
