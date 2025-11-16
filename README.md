# Signaling Server

WebRTC signaling server menggunakan Socket.io.

## Deploy ke Render (Gratis)

1. Push code ke GitHub
2. Buka https://render.com
3. New → Web Service
4. Connect GitHub repo
5. Settings:
   - **Name**: `your-signaling-server` (atau nama lain)
   - **Runtime**: Node
   - **Build Command**: `npm install`
   - **Start Command**: `npm start` (atau `node server.js`)
   - **Environment**: Node 18, 20, atau 22
6. Klik "Create Web Service"
7. Tunggu deploy (~2-3 menit)
8. Copy URL (misal: `https://your-signaling-server.onrender.com`)

**PENTING:** Pastikan Start Command adalah `npm start` atau `node server.js`, bukan `node index.js`!

## Deploy ke Railway (Gratis dengan credit)

1. Push code ke GitHub
2. Buka https://railway.app
3. New Project → Deploy from GitHub
4. Select repo
5. Railway auto-detect → deploy
6. Copy URL (misal: `https://your-app.railway.app`)

## Environment Variables

- `PORT`: Port untuk listen (default: 3001)
- `HOST`: Host untuk bind (default: 0.0.0.0)

## Local Development

```bash
npm install
npm start
```

Server akan jalan di `http://localhost:3001`
