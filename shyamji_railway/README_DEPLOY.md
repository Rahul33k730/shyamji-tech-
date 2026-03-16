# 🚀 Railway Deployment Guide — Shyamji Tech

## Quick Deploy to Railway

### Step 1 — Push to GitHub
Push this repository to a GitHub repo (public or private).

### Step 2 — Create a New Project on Railway
1. Go to [railway.app](https://railway.app) → **New Project**
2. Select **Deploy from GitHub repo** → choose your repo
3. Railway will auto-detect `railway.toml` and use the correct build/start commands

### Step 3 — Add a PostgreSQL Database
1. Inside your Railway project, click **+ Add Service** → **Database** → **PostgreSQL**
2. Once created, click the PostgreSQL service → **Variables** tab
3. Copy the `DATABASE_URL` value

### Step 4 — Set Environment Variables
In your Railway **backend service**, go to **Variables** and add:

| Variable | Value |
|---|---|
| `DATABASE_URL` | *(paste from PostgreSQL plugin)* |
| `JWT_SECRET` | *(any long random string)* |
| `NODE_ENV` | `production` |
| `CLOUDINARY_CLOUD_NAME` | *(from cloudinary.com)* |
| `CLOUDINARY_API_KEY` | *(from cloudinary.com)* |
| `CLOUDINARY_API_SECRET` | *(from cloudinary.com)* |
| `GEMINI_API_KEY` | *(from Google AI Studio — for chatbot)* |
| `ADMIN_USERNAME` | *(your admin login email)* |
| `ADMIN_PASSWORD` | *(your admin login password)* |

> ⚠️ **Important:** Railway automatically sets `DATABASE_URL` if you link the PostgreSQL plugin.  
> Go to your service → **Variables** → click **Link** next to the PostgreSQL service.

### Step 5 — Seed the Database (First Deploy Only)
After your first successful deploy, open a Railway shell or run via CLI:
```bash
railway run npm run seed
```
This creates your admin account and initial hero content.

### Step 6 — Done! 🎉
Railway will build and deploy automatically on every push to your main branch.

---

## Build & Start Commands (auto-configured in `railway.toml`)
| | Command |
|---|---|
| **Build** | `npm run build` |
| **Start** | `npm start` |

The build command:
1. Installs backend dependencies
2. Generates the Prisma client
3. Installs frontend dependencies
4. Builds the React app

The start command:
1. Runs `prisma db push` to sync the database schema
2. Starts the Express server (which also serves the frontend)

---

## Local Development
```bash
# 1. Clone repo and install
npm run install-all

# 2. Set up backend/.env (see backend/.env.example)

# 3. Push schema to local DB
npm run prisma:push

# 4. Seed the database
npm run seed

# 5. Run dev servers
npm run dev
```
