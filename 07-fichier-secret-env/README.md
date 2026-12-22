# Git Problèmes #7 : Un fichier secret (.env) poussé sur GitHub

[![Regarder la vidéo](https://img.youtube.com/vi/0pyNQz1tle0/maxresdefault.jpg)](https://www.youtube.com/watch?v=0pyNQz1tle0)

📺 **Vidéo :** [Fichier .env poussé sur GitHub ? Les bons réflexes (sécurité)](https://www.youtube.com/watch?v=0pyNQz1tle0)

## Comprendre

Des robots scannent GitHub en permanence pour trouver des clés. Un secret publié, même quelques secondes, doit être considéré comme **compromis**.

## ✅ La solution

### Réflexe 1 : changer le secret (le plus important)

Change le mot de passe et **régénère les clés API** sur les sites concernés. L'ancien secret ne sert plus à rien.

### Réflexe 2 : retirer le fichier du suivi

```bash
echo ".env" >> .gitignore
git rm --cached .env           # retire du suivi, le fichier reste sur ton PC
git commit -m "Retirer .env"
git push
```

### Réflexe 3 (si besoin) : nettoyer l'historique

Le fichier est encore dans les anciens commits. Pour l'effacer complètement :

```bash
pip install git-filter-repo
git filter-repo --path .env --invert-paths
git remote add origin https://github.com/TON-PSEUDO/TON-DEPOT.git   # filter-repo retire le lien origin
git push --force -u origin main   # cas exceptionnel : préviens ton équipe (re-clone)
```

---

💡 Prévenir : `.gitignore` avec `.env` dès le début du projet, et partager un `.env.example` (les noms des variables, sans les valeurs).

---

⬅️ [Retour au sommaire](../README.md) · Prochain épisode : **Your local changes would be overwritten**
