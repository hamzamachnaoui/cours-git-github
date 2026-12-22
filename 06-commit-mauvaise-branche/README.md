# Git Problèmes #6 : Commit sur la mauvaise branche

[![Regarder la vidéo](https://img.youtube.com/vi/BSmsmyP-zCc/maxresdefault.jpg)](https://www.youtube.com/watch?v=BSmsmyP-zCc)

📺 **Vidéo :** [Commit sur la mauvaise branche Git ? Le déplacer en 3 commandes](https://www.youtube.com/watch?v=BSmsmyP-zCc)

## Comprendre

Tu as commité sur `main` au lieu de ta branche. Pas grave : on déplace le commit.

## ✅ La solution

### Cas 1 : la branche n'existe pas encore

```bash
git branch formulaire          # la branche contient déjà ton commit
git reset --hard HEAD~1        # main recule d'un commit (⚠️ sans modifs en cours)
git switch formulaire
```

### Cas 2 : la bonne branche existe déjà

```bash
git log --oneline              # noter l'identifiant, ex : 7c3d2e1
git switch formulaire
git cherry-pick 7c3d2e1        # copier le commit ici
git switch main
git reset --hard HEAD~1        # le retirer de main
```

### Cas 3 : pas encore commité

```bash
git switch -c formulaire       # nouvelle branche : tes modifs te suivent
# ou, si la branche existe :
git stash
git switch formulaire
git stash pop
```

### Déjà poussé sur main ?

```bash
git switch formulaire && git cherry-pick 7c3d2e1
git switch main && git revert 7c3d2e1
```

---

💡 Vérifie la branche avec `git status` avant de commiter, et affiche-la en permanence dans ton terminal / VS Code.

---

⬅️ [Retour au sommaire](../README.md) · Prochain épisode : **Fichier secret (.env) poussé sur GitHub**
