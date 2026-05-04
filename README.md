# ☁️ CloudVault — Stockage & Partage de Fichiers

Application web complète de stockage et partage de fichiers avec authentification sécurisée.

## 🚀 Installation & Démarrage

### Prérequis
- [Node.js](https://nodejs.org/) v18 ou supérieur

### Étapes

```bash
# 1. Entrer dans le dossier
cd cloudvault

# 2. Installer les dépendances
npm install

# 3. Lancer le serveur
npm start
```

Ouvrez ensuite votre navigateur sur **http://localhost:3000**

---

## 📁 Structure du projet

```
cloudvault/
├── server/
│   ├── index.js              ← Serveur Express principal
│   ├── db.js                 ← Base de données JSON (lowdb)
│   ├── middleware/auth.js    ← Authentification JWT
│   └── routes/
│       ├── auth.js           ← /api/auth/login & /register
│       ├── files.js          ← /api/files (upload, download, partage)
│       └── users.js          ← /api/users (profil, recherche)
├── client/
│   └── index.html            ← Frontend complet (HTML/CSS/JS)
├── uploads/                  ← Fichiers stockés sur disque
├── data/
│   └── db.json               ← Base de données (créée au démarrage)
└── package.json
```

---

## 🔐 Fonctionnalités

### Authentification
- Inscription avec nom d'utilisateur + mot de passe (haché avec bcrypt)
- Connexion avec token JWT (valable 7 jours)
- Reconnexion automatique

### Gestion des fichiers
- Upload multiple par clic ou glisser-déposer
- Barre de progression en temps réel
- Téléchargement sécurisé (authentifié)
- Suppression avec confirmation
- Limite : 100 Mo par fichier

### Aperçu
- Images affichées directement
- Lecteur vidéo intégré
- Lecteur audio intégré
- Icône pour les autres types

### Partage
- Partage avec n'importe quel utilisateur enregistré
- Autocomplétion lors de la recherche d'utilisateur
- Retrait d'un partage à tout moment
- Section "Fichiers reçus" dédiée

### Interface
- Filtres par type (images, vidéos, audio, documents)
- Barre de recherche
- Indicateur de stockage utilisé
- Déconnexion

---

## 🔧 API Endpoints

| Méthode | Route | Description |
|---------|-------|-------------|
| POST | /api/auth/register | Créer un compte |
| POST | /api/auth/login | Se connecter |
| GET | /api/users/me | Profil + stats |
| GET | /api/users/search?q= | Rechercher un utilisateur |
| GET | /api/files | Mes fichiers |
| POST | /api/files | Uploader des fichiers |
| GET | /api/files/shared | Fichiers reçus |
| GET | /api/files/:id/download | Télécharger un fichier |
| DELETE | /api/files/:id | Supprimer un fichier |
| POST | /api/files/:id/share | Partager avec un utilisateur |
| DELETE | /api/files/:id/share/:userId | Retirer un partage |
| GET | /api/files/:id/shares | Liste des partages |

---

## 🛠️ Personnalisation

### Changer la limite de taille des fichiers
Dans `server/routes/files.js`, modifier :
```js
limits: { fileSize: 100 * 1024 * 1024 }  // 100 Mo → changer cette valeur
```

### Changer le port
Dans `server/index.js` :
```js
const PORT = 3000;  // Changer ici
```

### Mettre en production
1. Changer `JWT_SECRET` dans `server/middleware/auth.js`
2. Utiliser un vrai chemin pour les uploads (ex: stockage cloud S3)
3. Ajouter HTTPS (reverse proxy nginx)

---

## 📦 Dépendances

| Package | Rôle |
|---------|------|
| express | Serveur HTTP |
| multer | Upload de fichiers |
| lowdb | Base de données JSON simple |
| bcryptjs | Hachage des mots de passe |
| jsonwebtoken | Authentification JWT |
| cors | Gestion CORS |
| uuid | Identifiants uniques |
