# Deployment Guide

## Option 1: Deploy Backend on Vercel (Easiest)

### Step 1: Deploy Backend
1. Go to [Vercel Dashboard](https://vercel.com/dashboard)
2. Click "Add New" → "Project"
3. Import your GitHub repo: `RohanSinghJaglan/suh_proj_zubi`
4. Configure:
   - **Project Name**: `magic-robot-backend` (or any name)
   - **Root Directory**: `server` ⚠️ IMPORTANT
   - **Framework Preset**: Other
5. Add Environment Variable:
   - Key: `GEMINI_API_KEY`
   - Value: `AIzaSyCW0kir6R6iSYMJT60hHTEFSoh1lQKQ0zI`
6. Click "Deploy"
7. Wait for deployment (2-3 minutes)
8. Copy your backend URL (e.g., `https://magic-robot-backend.vercel.app`)

### Step 2: Update Frontend Environment Variables
1. Go to your frontend Vercel project: `suh-proj-zubi`
2. Settings → Environment Variables
3. Add/Update:
   - `VITE_BACKEND_URL` = Your backend URL (e.g., `https://magic-robot-backend.vercel.app`)
   - `VITE_VAPI_PUBLIC_KEY` = `233d78e2-0fe2-4409-81c9-6c37412e0db7`
   - `VITE_VAPI_ASSISTANT_ID` = `eba025c6-35e7-4707-b484-3e13f7429652`
4. Go to Deployments → Click "..." on latest → "Redeploy"

### Step 3: Test
- Backend: `https://your-backend-url.vercel.app/health`
- Frontend: `https://suh-proj-zubi.vercel.app`

---

## Option 2: Deploy Backend on Render (Free Tier)

1. Go to [Render Dashboard](https://dashboard.render.com/)
2. Click "New +" → "Web Service"
3. Connect your GitHub repo: `RohanSinghJaglan/suh_proj_zubi`
4. Configure:
   - **Name**: magic-robot-backend
   - **Root Directory**: `server`
   - **Environment**: Node
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Instance Type**: Free
5. Add Environment Variable:
   - Key: `GEMINI_API_KEY`
   - Value: (your Gemini API key from .env)
6. Click "Create Web Service"
7. Wait for deployment (5-10 minutes)
8. Copy your backend URL (e.g., `https://magic-robot-backend.onrender.com`)

## Frontend Deployment (Vercel)

1. Go to your Vercel project settings
2. Add Environment Variable:
   - **Name**: `VITE_BACKEND_URL`
   - **Value**: Your Render backend URL (e.g., `https://magic-robot-backend.onrender.com`)
3. Add your other environment variables:
   - `VITE_VAPI_PUBLIC_KEY`
   - `VITE_VAPI_ASSISTANT_ID`
4. Redeploy from Vercel dashboard or push new commit

## Alternative: Railway Deployment

If you prefer Railway for backend:

1. Go to [Railway](https://railway.app/)
2. New Project → Deploy from GitHub
3. Select your repo and `server` directory
4. Add environment variable: `GEMINI_API_KEY`
5. Railway will auto-detect Node.js and deploy
6. Copy the generated URL and use it in Vercel

## Testing

After deployment:
- Backend health check: `https://your-backend-url.com/health`
- Frontend should now connect to production backend
