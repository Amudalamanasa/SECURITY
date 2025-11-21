# 🚀 Deploy CyberShield to Vercel - Step by Step Guide

## Quick Deploy (3 Methods)

### Method 1: Deploy via Vercel Website (Easiest - Recommended) ⭐

#### Step 1: Push to GitHub

1. **Create a GitHub repository:**
   - Go to [github.com](https://github.com) and sign in
   - Click the "+" icon → "New repository"
   - Name it: `cybershield-frontend` (or any name)
   - Make it **Public** (or Private if you have a paid GitHub account)
   - Click "Create repository"

2. **Push your code to GitHub:**
   
   Open PowerShell or Command Prompt in your project folder and run:

   ```bash
   git init
   git add .
   git commit -m "Initial commit - CyberShield Frontend"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   git push -u origin main
   ```
   
   Replace `YOUR_USERNAME` and `YOUR_REPO_NAME` with your actual GitHub username and repository name.

#### Step 2: Deploy on Vercel

1. **Go to Vercel:**
   - Visit [vercel.com](https://vercel.com)
   - Click **"Sign Up"** (or "Log In" if you have an account)
   - Choose **"Continue with GitHub"** (easiest option)

2. **Import your project:**
   - After logging in, click **"Add New..."** → **"Project"**
   - You'll see your GitHub repositories
   - Find and click **"Import"** next to your `cybershield-frontend` repository

3. **Configure project:**
   - **Framework Preset:** Leave as "Other" or select "Other"
   - **Root Directory:** Leave as `./` (default)
   - **Build Command:** Leave empty (no build needed)
   - **Output Directory:** Leave empty
   - **Install Command:** Leave empty

4. **Deploy:**
   - Click **"Deploy"** button
   - Wait 1-2 minutes for deployment
   - ✅ **Done!** Your site is live!

5. **Get your URL:**
   - After deployment, you'll see: `https://your-project-name.vercel.app`
   - Click it to view your live site!

---

### Method 2: Deploy via Vercel CLI (Command Line)

#### Step 1: Install Vercel CLI

```bash
npm install -g vercel
```

#### Step 2: Login

```bash
vercel login
```

This will open your browser to authenticate.

#### Step 3: Deploy

From your project folder:

```bash
vercel
```

Answer the prompts:
- **Set up and deploy?** → Type `Y` and press Enter
- **Which scope?** → Select your account
- **Link to existing project?** → Type `N` and press Enter
- **Project name?** → Press Enter (uses folder name) or type a name
- **Directory?** → Press Enter (uses current directory `./`)
- **Override settings?** → Type `N` and press Enter

#### Step 4: Deploy to Production

```bash
vercel --prod
```

Your site will be live at the URL shown!

---

### Method 3: Drag & Drop (No Git Required)

1. **Install Vercel CLI:**
   ```bash
   npm install -g vercel
   ```

2. **Deploy from folder:**
   ```bash
   cd C:\Users\91852\OneDrive\Desktop\Frontend
   vercel
   ```

   Follow the prompts and your site will be deployed!

---

## ✅ After Deployment

### Automatic Updates
- Every time you push to GitHub, Vercel automatically redeploys your site
- You get a new URL for each deployment
- Production URL stays the same

### Custom Domain (Optional)
1. Go to your project on Vercel dashboard
2. Click **"Settings"** → **"Domains"**
3. Add your custom domain (e.g., `cybershield.com`)

### View Deployments
- Go to [vercel.com/dashboard](https://vercel.com/dashboard)
- Click on your project
- See all deployments and their status

---

## 🔧 Troubleshooting

### Issue: "Build failed"
**Solution:** This is a static site, so no build is needed. Make sure:
- Build Command is **empty**
- Output Directory is **empty** or `./`

### Issue: "404 on pages"
**Solution:** The `vercel.json` is already configured correctly. Make sure all HTML files are in the root directory.

### Issue: "Assets not loading"
**Solution:** Check that file paths use relative paths (they already do):
- ✅ `css/style.css` (correct)
- ❌ `/css/style.css` (might cause issues)

### Issue: "Can't find threats.json"
**Solution:** Make sure the `data/` folder is included in your git repository.

---

## 📝 Quick Checklist

Before deploying, make sure:
- [x] All files are saved
- [x] `vercel.json` exists (✅ already created)
- [x] `.gitignore` exists (✅ already created)
- [x] All HTML files are in root directory
- [x] CSS files are in `css/` folder
- [x] JS files are in `js/` folder
- [x] Data files are in `data/` folder

---

## 🎉 You're All Set!

Your CyberShield Frontend is ready to deploy. Choose any method above and your site will be live in minutes!

**Need help?** Check [Vercel Documentation](https://vercel.com/docs) or [Vercel Support](https://vercel.com/support)

