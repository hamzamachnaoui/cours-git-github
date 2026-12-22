# Git Problèmes #3 : Support for password authentication was removed

[![Regarder la vidéo](https://img.youtube.com/vi/q1ohsj3KXkE/maxresdefault.jpg)](https://www.youtube.com/watch?v=q1ohsj3KXkE)

📺 **Vidéo :** [GitHub refuse ton mot de passe ? « Password authentication was removed » : la solution](https://www.youtube.com/watch?v=q1ohsj3KXkE)

## L'erreur

```
remote: Support for password authentication was removed on August 13, 2021.
remote: Please see https://docs.github.com/... for more information.
fatal: Authentication failed for 'https://github.com/TON-PSEUDO/TON-DEPOT.git/'
```

## Pourquoi

Depuis août 2021, GitHub **n'accepte plus le mot de passe de ton compte** pour les commandes Git en HTTPS (sécurité).
À la place : connexion par le **navigateur**, **token**, ou **clé SSH** (épisode 2).

## ✅ La solution

### Solution 1 : le navigateur (la plus simple)

Sur Windows, Git est installé avec un gestionnaire d'identifiants (Git Credential Manager).
Au prochain `git push`, choisis **Sign in with your browser** et connecte-toi : c'est enregistré de façon sécurisée.

### Solution 2 : un token

1. GitHub → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
2. Un nom, une **date d'expiration**.
3. **Repository access** : ton dépôt. **Permissions → Contents : Read and write**.
4. **Generate token** et **copie-le tout de suite** (affiché une seule fois).

```bash
git push
# Username: ton-pseudo-github
# Password: <colle le token>   (rien ne s'affiche : normal)
```

### Option : GitHub CLI

```bash
gh auth login
```

---

⚠️ Un token = un mot de passe : jamais dans ton code, jamais partagé. Permissions minimales, date d'expiration, et supprime-le au moindre doute.

---

⬅️ [Retour au sommaire](../README.md) · Prochain épisode : **Conflit de fusion**
