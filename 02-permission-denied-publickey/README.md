# Git Problèmes #2 : Permission denied (publickey)

[![Regarder la vidéo](https://img.youtube.com/vi/4vg93fxtAyw/maxresdefault.jpg)](https://www.youtube.com/watch?v=4vg93fxtAyw)

📺 **Vidéo :** [Git « Permission denied (publickey) » : créer et ajouter sa clé SSH](https://www.youtube.com/watch?v=4vg93fxtAyw)

## L'erreur

```
git@github.com: Permission denied (publickey).
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```

## Pourquoi

Ton dépôt utilise une adresse **SSH** (`git@github.com:...`). GitHub vérifie ton identité avec une **paire de clés** :

- 🔒 **clé publique** (`id_ed25519.pub`) = le cadenas, à donner à GitHub ;
- 🔑 **clé privée** (`id_ed25519`) = la clé, qui reste sur ton ordinateur. **Ne la partage jamais.**

L'erreur veut dire : GitHub ne trouve aucune clé publique qui correspond à la tienne.

## ✅ La solution

### 1. Créer la clé

```bash
ls ~/.ssh                                        # déjà une clé id_ed25519 ?
ssh-keygen -t ed25519 -C "ton@email.com"         # sinon, la créer (Entrée, Entrée…)
eval "$(ssh-agent -s)"                           # démarrer l'agent SSH
ssh-add ~/.ssh/id_ed25519                        # ajouter la clé à l'agent
```

### 2. Ajouter la clé publique sur GitHub

```bash
cat ~/.ssh/id_ed25519.pub                        # copier TOUTE la ligne affichée
```

GitHub → **Settings** → **SSH and GPG keys** → **New SSH key** → colle la clé → **Add SSH key**.

### 3. Tester

```bash
ssh -T git@github.com
# Hi ton-pseudo! You've successfully authenticated...
git push
```

### Plan B : passer en HTTPS

```bash
git remote set-url origin https://github.com/TON-PSEUDO/TON-DEPOT.git
```
(connexion par le navigateur ou avec un token : voir l'épisode 3)

---

⚠️ Ne copie **jamais** le fichier `id_ed25519` (sans `.pub`) : c'est ta clé privée.

---

⬅️ [Retour au sommaire](../README.md) · Prochain épisode : **Password authentication was removed**
