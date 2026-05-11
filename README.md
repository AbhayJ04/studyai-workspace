# StudyAI — GitHub + Vercel Deployment Guide

## Project Structure

```
studyai-workspace/          ← your GitHub repo root
├── frontend/               ← deploy THIS folder to Vercel
│   ├── src/
│   │   ├── main.jsx
│   │   └── StudyAI_Workspace.jsx
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── vercel.json
├── backend/                ← deploy separately (Render/Railway)
│   ├── main.py
│   ├── requirements.txt
│   └── vercel.json
├── .gitignore
└── README.md
```

---

## Step 1 — Push to GitHub

```bash
# 1. Create folder and go into it
mkdir studyai-workspace && cd studyai-workspace

# 2. Copy all your files into this folder
#    (frontend/ and backend/ folders + .gitignore + README.md)

# 3. Copy your StudyAI_Workspace.jsx into frontend/src/
cp StudyAI_Workspace.jsx frontend/src/

# 4. Initialize git
git init
git add .
git commit -m "Initial StudyAI commit"

# 5. Create repo on GitHub (github.com → New Repository)
#    Name: studyai-workspace   Visibility: Public

# 6. Push
git remote add origin https://github.com/YOUR_USERNAME/studyai-workspace.git
git branch -M main
git push -u origin main
```

---

## Step 2 — Deploy Frontend on Vercel

### Method 1: Vercel Website (Recommended for beginners)

1. Go to https://vercel.com → Sign up with GitHub
2. Click **"Add New Project"**
3. Import your `studyai-workspace` repo
4. Set these options:
   - **Root Directory:** `frontend`  ← IMPORTANT
   - **Framework:** Vite
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
5. Click **Deploy**
6. Done! Your app is live at `https://studyai-workspace.vercel.app`

### Method 2: Vercel CLI

```bash
# Install Vercel CLI
npm install -g vercel

# Login
vercel login

# Go into frontend folder
cd frontend

# Deploy
vercel

# Answer the prompts:
# Set up and deploy? → Y
# Which scope? → your username
# Link to existing project? → N
# Project name? → studyai-workspace
# In which directory is your code? → ./
# Want to override settings? → N

# For production deploy:
vercel --prod
```

---

## Step 3 — Deploy Backend on Render (Free)

Vercel's Python support is limited for FastAPI with file uploads.
Use Render for the backend — it's free and much better for FastAPI.

1. Go to https://render.com → Sign up with GitHub
2. Click **New → Web Service**
3. Connect your `studyai-workspace` GitHub repo
4. Configure:

| Setting | Value |
|---------|-------|
| Name | studyai-backend |
| Root Directory | backend |
| Runtime | Python 3.11 |
| Build Command | `pip install -r requirements.txt` |
| Start Command | `uvicorn main:app --host 0.0.0.0 --port $PORT` |

5. Add Environment Variables:
```
ANTHROPIC_API_KEY  =  sk-ant-your-key-here
ALLOWED_ORIGINS    =  ["https://studyai-workspace.vercel.app"]
```

6. Click **Create Web Service**
7. Your backend will be at: `https://studyai-backend.onrender.com`

---

## Step 4 — Connect Frontend to Backend

After backend is deployed, add the backend URL to Vercel:

1. Go to your Vercel project → **Settings → Environment Variables**
2. Add:
```
Name:   VITE_API_URL
Value:  https://studyai-backend.onrender.com
```
3. Go to **Deployments → Redeploy**

Then in your `StudyAI_Workspace.jsx`, the API calls will use:
```js
const API_BASE = import.meta.env.VITE_API_URL || 'http://localhost:8000'
```

---

## Auto-Deploy on Every Push

Once set up, every `git push` automatically redeploys:
- Frontend → Vercel rebuilds in ~30 seconds
- Backend → Render redeploys in ~2 minutes

```bash
# Make a change, then:
git add .
git commit -m "Update notes UI"
git push
# → Both Vercel and Render auto-redeploy!
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Vercel build fails | Check Root Directory is set to `frontend` |
| Blank page on Vercel | Check `vercel.json` rewrites are present |
| Backend CORS error | Add your Vercel URL to `ALLOWED_ORIGINS` in Render |
| API key not working | Check environment variable name matches exactly |
| Render backend sleeps | Free tier sleeps after 15min inactivity — upgrade or use Railway |
