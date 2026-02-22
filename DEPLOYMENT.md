# Deployment Guide

## Backend Deployment (Render)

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
