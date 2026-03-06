# 🎵 Répertoire Musical — Guide de déploiement sur Railway

## Ce que vous allez obtenir
Une application web accessible via un lien (ex: `repertoire-groupe.railway.app`)
que tous vos membres peuvent ouvrir dans leur navigateur, sur PC ou téléphone.

---

## Étape 1 — Créer un compte GitHub (gratuit)
1. Allez sur https://github.com
2. Cliquez **Sign up** → créez un compte avec votre email
3. Vérifiez votre email

---

## Étape 2 — Mettre le projet sur GitHub
1. Une fois connecté sur GitHub, cliquez le bouton **+** en haut à droite → **New repository**
2. Nommez-le `repertoire-musical`
3. Laissez **Public** coché → cliquez **Create repository**
4. Sur la page qui s'affiche, cliquez **uploading an existing file**
5. Décompressez le ZIP `repertoire-musical-web.zip` sur votre PC
6. **Glissez-déposez tout le contenu** du dossier dans la page GitHub
7. Cliquez **Commit changes** (bouton vert en bas)

---

## Étape 3 — Créer un compte Railway (gratuit)
1. Allez sur https://railway.app
2. Cliquez **Start a New Project** → **Login with GitHub**
3. Autorisez Railway à accéder à votre GitHub

---

## Étape 4 — Déployer l'application
1. Sur Railway, cliquez **New Project**
2. Choisissez **Deploy from GitHub repo**
3. Sélectionnez votre repo `repertoire-musical`
4. Railway détecte automatiquement le projet Node.js et lance le déploiement
5. Attendez 2-3 minutes que le déploiement se termine (barre de progression verte)

---

## Étape 5 — Obtenir votre lien public
1. Dans Railway, cliquez sur votre projet
2. Cliquez sur l'onglet **Settings**
3. Dans la section **Domains**, cliquez **Generate Domain**
4. Railway vous donne un lien du type `https://repertoire-musical-xxxx.railway.app`
5. ✅ **Ce lien est votre application !** Partagez-le à votre équipe.

---

## Étape 6 — Configurer vos PINs (IMPORTANT)
À la première ouverture, les PINs par défaut sont :
- **PIN Contributeur** : `1234`
- **PIN Admin** : `0000`

**Changez-les immédiatement :**
1. Ouvrez votre application
2. Cliquez ⚙ en haut à droite
3. Entrez le PIN Admin `0000`
4. Changez le PIN Contributeur (partagez-le aux membres de confiance)
5. Changez le PIN Admin (gardez-le uniquement pour vous)

---

## Résumé des PINs
| PIN | Qui le connaît | Permet de |
|-----|---------------|-----------|
| PIN Contributeur | Membres de confiance | Ajouter / modifier / supprimer des chants |
| PIN Admin | Vous uniquement | Modifier les paramètres, changer les PINs, gérer les catégories |

---

## En cas de problème
- **L'app ne s'ouvre pas** → attendez 30 secondes (le serveur se réveille)
- **Erreur au déploiement** → vérifiez que tous les fichiers sont bien uploadés sur GitHub
- **Données perdues** → impossible, Railway conserve les données en permanence

---

## Pour mettre à jour l'application plus tard
Si vous souhaitez modifier l'interface ou ajouter des fonctionnalités :
1. Modifiez les fichiers sur GitHub (bouton ✏ sur chaque fichier)
2. Railway redéploie automatiquement en 2-3 minutes
