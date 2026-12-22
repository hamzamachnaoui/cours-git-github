# Git Problèmes #8 : Your local changes would be overwritten

[![Regarder la vidéo](https://img.youtube.com/vi/OE3f9y_PO4c/maxresdefault.jpg)](https://www.youtube.com/watch?v=OE3f9y_PO4c)

📺 **Vidéo :** [Git « Your local changes would be overwritten » : 3 solutions](https://www.youtube.com/watch?v=OE3f9y_PO4c)

## L'erreur

```
error: Your local changes to the following files would be overwritten by merge:
        index.html
Please commit your changes or stash them before you merge.
Aborting
```

## Pourquoi

Tu as des modifications **non commitées**, et le `git pull` (ou le changement de branche) les écraserait. Git s'arrête pour **protéger ton travail**.

## ✅ La solution

### Solution 1 : commiter

```bash
git add .
git commit -m "Mon travail"
git pull                       # conflit ? → voir l'épisode 4
```

### Solution 2 : mettre de côté (stash)

```bash
git stash                      # range tes modifs dans un "tiroir"
git pull
git stash pop                  # les récupère par-dessus la nouvelle version
```

### Solution 3 : abandonner ⚠️

```bash
git restore index.html         # retour à la version du dernier commit (définitif)
```

Même erreur avec `git switch` / `checkout` (« overwritten by checkout ») → **mêmes solutions**.

---

💡 Fais `git status` avant chaque pull ou changement de branche, et commite souvent.

---

⬅️ [Retour au sommaire](../README.md) · Prochain épisode : **detached HEAD**
