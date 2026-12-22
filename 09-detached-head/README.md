# Git Problèmes #9 : You are in 'detached HEAD' state

[![Regarder la vidéo](https://img.youtube.com/vi/u4QrlfV4vwA/maxresdefault.jpg)](https://www.youtube.com/watch?v=u4QrlfV4vwA)

📺 **Vidéo :** [Git « detached HEAD » : c'est grave ? Comprendre et en sortir](https://www.youtube.com/watch?v=u4QrlfV4vwA)

## L'erreur

```
Note: switching to 'a1b2c3d'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.
```

## Pourquoi

**HEAD** = « tu es ici » dans l'historique. Normalement, HEAD pointe sur une **branche** (ex : `main`).
En allant sur un commit précis, HEAD pointe **directement sur ce commit** : il est « détaché ». **Ce n'est pas une erreur.**

## ✅ La solution

### En sortir

```bash
git switch main
```

### Garder les commits faits en mode détaché

```bash
git switch -c experience       # AVANT de partir : crée une branche ici
```

Déjà parti ? Retrouve-les avec `git reflog` (épisode 10).

### Bonnes pratiques

```bash
git switch --detach a1b2c3d    # juste regarder une ancienne version
git switch -c correctif a1b2c3d   # travailler à partir d'un ancien commit
```

---

💡 Le message « you are leaving N commits behind » veut dire : crée une branche si tu veux garder ces commits.

---

⬅️ [Retour au sommaire](../README.md) · Prochain épisode : **Récupérer un commit perdu (git reflog)**
