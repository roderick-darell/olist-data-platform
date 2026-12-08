# Journal de bord

Une entrée par séance de travail, la plus récente en bas. Écrire juste après la séance, en 5 minutes, avec mes mots.
Ce journal sert à trois choses : voir ma progression, préparer les entretiens, et nourrir les posts LinkedIn.

---

## Modèle à copier

```
## Séance N : JJ/MM/AAAA (durée : Xh)

**Phase :** 

**Ce que j'ai fait**
- 

**Ce que j'ai appris**
- 

**Ce qui a bloqué et comment je l'ai résolu**
- 

**Prochaine étape**
- 
```

---

## Séance 1 : 05/12/2026

**Phase :** 0, préparation de l'environnement

**Ce que j'ai fait**
- Installation de WSL2.
- Activation de la virtualisation dans le BIOS.
- Installation de Docker Desktop.

**Ce que j'ai appris**
- (à compléter avec mes mots : pourquoi Docker a besoin de WSL2 sous Windows, différence entre le client `docker` et le moteur)

**Ce qui a bloqué et comment je l'ai résolu**
- WSL2 ne démarrait pas : la virtualisation était désactivée dans le BIOS. Résolu avec `wsl --install --no-distribution` puis activation de la virtualisation dans le BIOS.
- `docker` non reconnu : le terminal avait été ouvert avant l'installation. Résolu en rouvrant un terminal.
- `failed to connect to the docker API` : le moteur Docker n'était pas démarré. Résolu en lançant Docker Desktop.

**Prochaine étape**
- Installer les outils restants, créer le dépôt GitHub.

---

## Séance 2 : 08/12/2026

**Phase :** 0, préparation de l'environnement

**Ce que j'ai fait**
- Installation des outils en ligne de commande avec `winget`.
- Configuration d'une clé SSH pour GitHub.
- Création de l'environnement virtuel Python.
- Mise en place des fichiers de base du dépôt (journal, suivi des phases, README, .gitignore).
- Téléchargement du dataset Olist (9 CSV) dans `data/source/`, vérification de Docker (`hello-world`) et de la connexion SSH à GitHub.
- Commit de fin de phase 0.

**Ce que j'ai appris**
- (à compléter : à quoi sert un environnement virtuel et pourquoi l'activer à chaque séance, clé publique vs clé privée)

**Ce qui a bloqué et comment je l'ai résolu**
- `winget` ne trouvait pas DBeaver : identifiant changé, retrouvé avec `winget search dbeaver`.
- Activation du `.venv` bloquée : politique d'exécution PowerShell. Résolu avec `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.
- `.venv` créé dans mon dossier utilisateur au lieu du projet : supprimé et recréé dans le dépôt.
- `Permission denied (publickey)` au clonage SSH : (à compléter avec la solution qui a marché)
- `pip.exe` bloqué par le contrôle des applications de Windows : contourné avec `python -m pip install`.

**Prochaine étape**
- Phase 1 : exploration des données dans un notebook.
