# Git Problèmes #5 : Annuler son dernier commit

[![Regarder la vidéo](https://img.youtube.com/vi/6IENGSo5aiA/maxresdefault.jpg)](https://www.youtube.com/watch?v=6IENGSo5aiA)

📺 **Vidéo :** [Annuler son dernier commit Git (amend, reset, revert) sans tout casser](https://www.youtube.com/watch?v=6IENGSo5aiA)

## Comprendre

Presque tout se rattrape avec Git. La bonne commande dépend de **ton cas** et de si le commit est **déjà poussé** ou non.

## ✅ La solution

| Cas | Commande |
|---|---|
| 1. Faute dans le message | `git commit --amend -m "Nouveau message"` |
| 2. Fichier oublié | `git add fichier` puis `git commit --amend --no-edit` |
| 3. Annuler le commit, **garder** les modifs | `git reset --soft HEAD~1` |
| 4. Annuler le commit **et** les modifs ⚠️ | `git reset --hard HEAD~1` |
| 5. Commit **déjà sur GitHub** | `git revert HEAD` |

`git revert` crée un **nouveau commit** qui fait l'inverse : l'historique partagé reste intact.

---

🏆 Règle d'or : `--amend` et `reset` seulement pour les commits **pas encore poussés**. `revert` pour ceux déjà sur GitHub.

---

⬅️ [Retour au sommaire](../README.md) · Prochain épisode : **Commit sur la mauvaise branche**
