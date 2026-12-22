# Git Problèmes #10 : Récupérer un commit perdu : git reflog

[![Regarder la vidéo](https://img.youtube.com/vi/_6CJMFGfJFw/maxresdefault.jpg)](https://www.youtube.com/watch?v=_6CJMFGfJFw)

📺 **Vidéo :** [Récupérer un commit perdu avec git reflog (après un reset --hard)](https://www.youtube.com/watch?v=_6CJMFGfJFw)

## Comprendre

Le **reflog** est le journal de bord de HEAD : Git y note chaque déplacement (commit, reset, changement de branche…).
Un commit qui n'apparaît plus dans `git log` est souvent encore dans le reflog.

## ✅ La solution

```bash
git reflog
# a1b2c3d HEAD@{0}: reset: moving to HEAD~2
# 9f8e7d6 HEAD@{1}: commit: Ajouter le formulaire   ← le commit "perdu"
# 5e4d3c2 HEAD@{2}: commit: Changer le titre
# a1b2c3d HEAD@{3}: commit (initial): Premier commit
```

### Récupérer

```bash
git reset --hard 9f8e7d6       # revenir à ce commit
# ou, sans rien écraser :
git branch recup 9f8e7d6
```

### Branche supprimée

Retrouve son dernier commit dans `git reflog`, puis :

```bash
git switch -c ma-branche <id>
```

---

⚠️ Limites : le reflog est **local** (pas sur GitHub), gardé **~90 jours**, et ne contient **que des commits** : le travail jamais commité ne se récupère pas. Commite souvent !

---

⬅️ [Retour au sommaire](../README.md) · 🎉 Fin de la série !
