# Git Problèmes #4 : CONFLICT (content): Merge conflict

[![Regarder la vidéo](https://img.youtube.com/vi/54I1Btfe6kA/maxresdefault.jpg)](https://www.youtube.com/watch?v=54I1Btfe6kA)

📺 **Vidéo :** [Résoudre un conflit Git (merge conflict) facilement](https://www.youtube.com/watch?v=54I1Btfe6kA)

## L'erreur

```
Auto-merging index.html
CONFLICT (content): Merge conflict in index.html
Automatic merge failed; fix conflicts and then commit the result.
```

## Pourquoi

Deux branches ont modifié **la même ligne du même fichier**. Git ne peut pas deviner quelle version garder : il te demande de choisir.

```html
<h1>
<<<<<<< HEAD
  Mon super site        ← ta version (branche actuelle)
=======
  Bienvenue             ← la version de l'autre branche
>>>>>>> design
</h1>
```

## ✅ La solution

```bash
git status                     # fichiers en conflit : "both modified"
```

1. Ouvre le fichier et **choisis la version finale** (la tienne, l'autre, ou un mélange).
2. **Supprime les 3 lignes de marqueurs** (`<<<<<<<`, `=======`, `>>>>>>>`).
3. Dans VS Code : boutons **Accept Current / Accept Incoming / Accept Both**.
4. Enregistre, puis :

```bash
git add index.html
git commit                     # le message de merge est déjà prêt
```

Tout annuler et revenir avant le merge :

```bash
git merge --abort
```

---

💡 Moins de conflits : commits petits et fréquents, `git pull` souvent, et communique avec ton équipe.

---

⬅️ [Retour au sommaire](../README.md) · Prochain épisode : **Annuler son dernier commit**
