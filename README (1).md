# 🎮 Corrupted Crossroads — Online Multiplayer

Un clone web jouable du jeu Roblox **Corrupted Crossroads**, avec **multijoueur online jusqu'à 5 joueurs** (1 Corrupted + 4 Survivants), créé pour Maxime Garnier.

> **Inspiré du jeu Roblox Corrupted Crossroads** — projet personnel à but éducatif et non-commercial.

![Game preview](https://via.placeholder.com/800x400/1A1A1A/B8A9E8?text=Corrupted+Crossroads+Online)

---

## ✨ Fonctionnalités

- 🌐 **Multijoueur online jusqu'à 5 joueurs** (1 Corrupted vs 4 Survivants)
- 🎯 **Système de lobby** avec code de partie à partager (ex : `ABCD12`)
- 🕹️ **Action temps réel top-down** au clavier/souris
- 🗺️ **Map labyrinthique** avec 5 générateurs à activer
- ⚔️ **7 classes** (4 Survivants + 3 Corrupted) avec stats uniques
- ✨ **12 capacités** (mêlée, dash, soin, piège, téléportation, fumée, flash...)
- 🌫️ **Brouillard de guerre** pour les survivants
- 🤖 **Mode solo vs IA** + **co-op local** également disponibles

---

## 📦 Structure du projet

```
corrupted-crossroads-online/
├── client/              # Front-end React (Vite) — à déployer sur Vercel
│   ├── src/
│   │   ├── App.jsx
│   │   ├── game/        # Moteur de jeu (canvas, physique, IA)
│   │   ├── ui/          # Composants UI (lobby, HUD, menus)
│   │   └── data/        # Classes & capacités (JSON)
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
├── server/              # Backend Node.js + Socket.io — à déployer sur Render
│   ├── src/
│   │   ├── index.js     # Point d'entrée, websocket
│   │   ├── room.js      # Logique de lobby
│   │   └── game.js      # Logique serveur (état autoritatif)
│   └── package.json
│
└── README.md            # Ce fichier (guide de déploiement)
```

---

## 🚀 Déploiement — Guide pas-à-pas (15-30 min)

### Étape 1 : Récupérer le code

1. Tu as deux options :
   - **Option A (plus simple)** : utilise mon agent Zaro pour télécharger tous les fichiers depuis ce dossier vers ton ordinateur (demande-lui)
   - **Option B (devs)** : clone-le manuellement en copiant chaque fichier dans un dossier local sur ton PC

2. Tu devrais avoir un dossier `corrupted-crossroads-online/` avec `client/` et `server/` à l'intérieur.

3. Crée un compte **GitHub** (gratuit) si tu n'en as pas : https://github.com/signup

4. Crée un **nouveau repository** sur GitHub (par ex. `corrupted-crossroads`).

5. Pousse ton code dessus :
   ```bash
   cd corrupted-crossroads-online
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/TON_USER/corrupted-crossroads.git
   git push -u origin main
   ```

### Étape 2 : Déployer le serveur (Render — gratuit)

1. Crée un compte gratuit sur **Render** : https://render.com (login avec GitHub)

2. Clique **New +** → **Web Service**

3. Connecte ton repository GitHub `corrupted-crossroads`

4. Configure le service :
   - **Name** : `corrupted-crossroads-server`
   - **Root Directory** : `server`
   - **Runtime** : Node
   - **Build Command** : `npm install`
   - **Start Command** : `node src/index.js`
   - **Plan** : Free

5. Clique **Create Web Service**. Attends 2-3 min que Render build et démarre.

6. Une fois déployé, copie l'URL du serveur (ex : `https://corrupted-crossroads-server.onrender.com`). Tu en auras besoin à l'étape suivante.

> ⚠️ Le plan gratuit de Render endort le serveur après 15 min d'inactivité. Le premier joueur qui se connecte attendra ~30s pour le réveiller. Pour éviter ça : passe au plan payant (7$/mois) ou utilise [UptimeRobot](https://uptimerobot.com) pour pinger l'URL toutes les 5 min (gratuit).

### Étape 3 : Déployer le client (Vercel — gratuit)

1. Crée un compte gratuit sur **Vercel** : https://vercel.com (login avec GitHub)

2. Clique **Add New** → **Project**

3. Importe ton repository GitHub `corrupted-crossroads`

4. Configure :
   - **Root Directory** : `client` (clique "Edit" pour le changer)
   - **Framework Preset** : Vite (auto-détecté)
   - **Build Command** : `npm run build` (par défaut)
   - **Output Directory** : `dist` (par défaut)

5. Dans **Environment Variables**, ajoute :
   - **Name** : `VITE_SERVER_URL`
   - **Value** : l'URL Render copiée à l'étape 2 (ex : `https://corrupted-crossroads-server.onrender.com`)

6. Clique **Deploy**. Attends 1-2 min.

7. Une fois déployé, Vercel te donne une URL (ex : `https://corrupted-crossroads.vercel.app`). C'est ton site, partageable à tes amis ! 🎉

### Étape 4 : Tester avec un ami

1. Ouvre l'URL Vercel dans ton navigateur.
2. Clique **Créer une partie** → tu obtiens un code (ex : `ABCD12`).
3. Partage ce code à ton ami. Il va sur la même URL et clique **Rejoindre** avec ton code.
4. Quand tout le monde est prêt, l'hôte clique **Démarrer la partie**.

---

## 🎮 Commandes du jeu

| Touche | Action |
|---|---|
| **WASD** ou **flèches** | Déplacement |
| **Souris** | Visée |
| **Clic gauche** ou **F** | Attaque mêlée |
| **Q** | Capacité spéciale |
| **Shift** | Sprint (consomme la stamina) |
| **Echap** | Pause / Menu |

---

## 🛠️ Développement local

Si tu veux tester en local avant de déployer :

### Lancer le serveur
```bash
cd server
npm install
npm start
# Le serveur démarre sur http://localhost:3001
```

### Lancer le client
```bash
cd client
npm install
npm run dev
# Le client démarre sur http://localhost:5173
```

Le client se connecte automatiquement au serveur local en mode dev.

---

## 🧩 Étendre le jeu

- **Ajouter une classe** : éditer `client/src/data/classes.json` et `server/src/data/classes.json` (les deux doivent matcher)
- **Ajouter une capacité** : éditer `client/src/data/abilities.json` puis ajouter sa logique dans `server/src/game.js` (fonction `applyAbility`)
- **Modifier la map** : `client/src/data/map.json` (les murs sont calculés côté serveur aussi via `server/src/data/map.json`)

---

## ⚖️ Crédits & licence

- **Inspiration** : [Corrupted Crossroads](https://www.roblox.com) sur Roblox (jeu non-officiel)
- **Auteur** : Maxime Garnier (projet personnel d'apprentissage)
- **Licence** : MIT — fais-en ce que tu veux, mais c'est un projet fan, pas un produit commercial.

🎮 **Bon jeu !**
