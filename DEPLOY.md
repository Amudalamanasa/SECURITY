# Deploying CyberShield to Vercel

This guide will help you deploy your CyberShield Frontend project to Vercel.

## Prerequisites

- A GitHub account (recommended) or GitLab/Bitbucket
- Your project code pushed to a Git repository

## Method 1: Deploy via Vercel Dashboard (Easiest)

### Step 1: Push to GitHub

1. Create a new repository on GitHub (if you haven't already)
2. Initialize git in your project folder:
   ```bash
   git init
   git add .
   git commit -m "Initial commit - CyberShield Frontend"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   git push -u origin main
   ```

### Step 2: Deploy on Vercel

1. Go to [vercel.com](https://vercel.com)
2. Sign up or log in (you can use your GitHub account)
3. Click **"Add New Project"**
4. Import your GitHub repository
5. Vercel will auto-detect the settings:
   - **Framework Preset**: Other
   - **Root Directory**: `./` (leave as default)
   - **Build Command**: Leave empty (no build needed)
   - **Output Directory**: Leave empty
6. Click **"Deploy"**
7. Wait for deployment to complete (usually 1-2 minutes)
8. Your site will be live at `https://your-project-name.vercel.app`

## Method 2: Deploy via Vercel CLI

### Step 1: Install Vercel CLI

```bash
npm install -g vercel
```

### Step 2: Login to Vercel

```bash
vercel login
```

### Step 3: Deploy

From your project directory:

```bash
vercel
```

Follow the prompts:
- Set up and deploy? **Yes**
- Which scope? Select your account
- Link to existing project? **No**
- Project name? (Press Enter for default or type a name)
- Directory? (Press Enter for `./`)
- Override settings? **No**

### Step 4: Deploy to Production

```bash
vercel --prod
```

## Method 3: One-Click Deploy

You can also use the button below (if you have the repo on GitHub):

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/YOUR_USERNAME/YOUR_REPO_NAME)

## Post-Deployment

After deployment:

1. **Custom Domain** (Optional):
   - Go to your project settings on Vercel
   - Click "Domains"
   - Add your custom domain

2. **Environment Variables** (if needed later):
   - Go to Project Settings → Environment Variables
   - Add any required variables

3. **Automatic Deployments**:
   - Every push to `main` branch will trigger a new deployment
   - Preview deployments are created for pull requests

## Troubleshooting

### Issue: 404 errors on routes
- **Solution**: The `vercel.json` file is already configured to handle routing correctly.

### Issue: Assets not loading
- **Solution**: Make sure all file paths are relative (they already are in this project).

### Issue: CORS errors
- **Solution**: Vercel handles CORS automatically for static files.

## Project Structure for Vercel

Your project is already configured correctly:
- ✅ `vercel.json` - Deployment configuration
- ✅ Static HTML files in root
- ✅ CSS in `/css` folder
- ✅ JavaScript in `/js` folder
- ✅ Data in `/data` folder

## Need Help?

- [Vercel Documentation](https://vercel.com/docs)
- [Vercel Support](https://vercel.com/support)

