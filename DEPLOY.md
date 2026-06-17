# 🚀 Guide de déploiement rapide

## 📋 Checklist en 4 étapes

### 1. Créer un compte GitHub (si pas déjà fait)
→ https://github.com/signup

### 2. Mettre le code sur GitHub
1. Crée un nouveau repository : https://github.com/new (par ex. `corrupted-crossroads`, en privé ou public)
2. Sur ton ordinateur, télécharge tout le contenu du dossier `/projects/corrupted-crossroads-online/`
3. Pousse-le sur GitHub :
   ```bash
   cd corrupted-crossroads-online
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/TON_USER/corrupted-crossroads.git
   git push -u origin main
   ```

### 3. Déployer le SERVEUR sur Render (gratuit)
1. Va sur https://render.com → connecte-toi avec GitHub
2. Clique **New +** → **Web Service**
3. Choisis ton repository `corrupted-crossroads`
4. Configure :
   - **Name** : `corrupted-crossroads-server`
   - **Root Directory** : `server`
   - **Build Command** : `npm install`
   - **Start Command** : `node src/index.js`
   - **Plan** : Free
5. Clique **Create Web Service**, attends 2-3 min
6. **Copie l'URL** affichée tout en haut (ex : `https://corrupted-crossroads-server.onrender.com`)

### 4. Déployer le CLIENT sur Vercel (gratuit)
1. Va sur https://vercel.com → connecte-toi avec GitHub
2. Clique **Add New** → **Project**
3. Choisis ton repository `corrupted-crossroads`
4. Configure :
   - **Root Directory** : `client` (clique **Edit** pour le changer)
   - **Framework Preset** : Vite (auto-détecté)
5. Dans la section **Environment Variables**, ajoute :
   - **Name** : `VITE_SERVER_URL`
   - **Value** : l'URL Render copiée à l'étape 3
6. Clique **Deploy**, attends 1-2 min
7. C'est fini ! Vercel te donne une URL → c'est ton site

---

## ⚠️ Limitations du plan gratuit Render

Render endort le serveur après 15 min d'inactivité. Le premier joueur qui se connecte attend ~30s pour le réveiller.

**Solutions** :
- Plan payant Render (7$/mois) → toujours actif
- Plus simple : utilise [UptimeRobot](https://uptimerobot.com) pour pinger l'URL toutes les 5 min (gratuit)

---

## 🧪 Tester localement avant de déployer

### Terminal 1 — Serveur
```bash
cd server
npm install
npm start
```

### Terminal 2 — Client
```bash
cd client
npm install
npm run dev
```

Ouvre http://localhost:5173 dans deux onglets pour tester en multi.

---

## 🆘 Problèmes fréquents

**Le client ne se connecte pas au serveur en prod**
→ Vérifie que `VITE_SERVER_URL` est bien défini dans Vercel (et redéploie après modification)
→ Vérifie que ton serveur Render est en ligne (visite l'URL, tu dois voir un JSON `{"name":"Corrupted Crossroads server"...}`)

**Le serveur Render plante au démarrage**
→ Vérifie que **Root Directory** = `server` (pas la racine du repo)
→ Vérifie les logs de build dans Render

**Erreur CORS**
→ Le serveur autorise déjà toutes les origines, mais si tu déploies ailleurs, vérifie `server/src/index.js` ligne `cors: { origin: '*' }`

---

🎮 **Partage l'URL Vercel à tes amis et amusez-vous !**
