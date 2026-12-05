# Réponses aux questions - Atelier Git en binôme
**Membres du binôme :**
- Étudiant A : Anouar Bzyaz
- Étudiant B : Khadlouk

---

## Partie Étudiant A

### Exercice 1 : Partager un dépôt distant
**a) Que représente `origin` ?**
`origin` est le nom par défaut donné par Git à l'alias (l'adresse URL) du dépôt distant hébergé sur GitHub, auquel notre dépôt local est relié.

**b) Quelle est la différence entre `git clone` et `git pull` ?**
- `git clone` sert à télécharger pour la première fois l'intégralité d'un dépôt distant sur son ordinateur (il crée le dossier et configure automatiquement `origin`).
- `git pull` sert à mettre à jour un dépôt local déjà existant en récupérant et en fusionnant les nouvelles modifications publiées sur le dépôt distant.

**c) Pourquoi le push de B a-t-il été refusé en partie C ?**
Le push de B a été refusé car le dépôt distant contenait déjà un nouveau commit effectué par A (`a.txt`) que B n'avait pas encore récupéré en local. Git bloque l'envoi pour éviter d'écraser l'historique distant et exige de faire un `git pull` d'abord.

---

## Partie Étudiant B

### Exercice 2 : Enregistrer son travail pas à pas
**a) Quelle est la différence entre `git add` et `git commit` ?**
- `git add` place les fichiers modifiés ou créés dans la zone de préparation (*staging area*), indiquant à Git quels changements feront partie du prochain enregistrement.
- `git commit` enregistre définitivement ces changements préparés dans l'historique local du dépôt, accompagnés d'un message descriptif.

**b) Que signifient les états « untracked », « modified » et « staged » ?**
- **Untracked (non suivi) :** Le fichier est nouveau dans le dossier et Git ne suit pas encore son historique.
- **Modified (modifié) :** Un fichier déjà suivi par Git a été modifié, mais les changements n'ont pas encore été ajoutés à la zone de préparation.
- **Staged (préparé / indexé) :** Les modifications ont été ajoutées avec `git add` et sont prêtes à être enregistrées lors du prochain `git commit`.

**c) Pourquoi n'a-t-on pas eu besoin de `git init` dans la partie B ?**
Parce que le dossier `atelier-git-binome` était déjà un dépôt Git initialisé (soit via `git init` en partie A pour A, soit via `git clone` pour B, qui initialise automatiquement le dossier `.git`).

### Exercice 3 : Branches, fusion
**a) À quoi sert une branche dans un travail d'équipe ?**
Une branche permet de développer une nouvelle fonctionnalité ou de travailler sur sa propre partie du projet de manière isolée, sans risquer de casser le code principal (`main`) ni de gêner le travail des autres membres de l'équipe avant que tout ne soit prêt à être fusionné.
