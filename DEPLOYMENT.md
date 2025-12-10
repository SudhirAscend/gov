# Deployment Guide - Vercel

## 🚀 Deploy to Vercel

Your project is ready to deploy! Follow these steps:

### Option 1: Deploy via Vercel CLI (Recommended)

1. **Make sure you're logged in:**
   ```bash
   vercel login
   ```

2. **Deploy to production:**
   ```bash
   vercel --prod
   ```

3. **Follow the prompts:**
   - Set up and deploy? → **Yes**
   - Which scope? → Select your account/team
   - Link to existing project? → **No** (for first deployment)
   - Project name? → `engagement` or your preferred name
   - Directory? → `./` (current directory)
   - Override settings? → **No**

4. **Your site will be live at:** `https://your-project-name.vercel.app`

### Option 2: Deploy via Vercel Dashboard

1. **Go to:** https://vercel.com/new

2. **Import your Git repository:**
   - Connect GitHub/GitLab/Bitbucket
   - Or drag and drop your project folder

3. **Configure project:**
   - Framework Preset: **Next.js**
   - Root Directory: `./`
   - Build Command: `npm run build`
   - Output Directory: `.next`

4. **Deploy!**

### Option 3: Quick Deploy (One Command)

```bash
vercel --prod --yes
```

## 📝 Environment Variables (if needed)

If you need environment variables:

1. Go to Vercel Dashboard → Your Project → Settings → Environment Variables
2. Add any required variables
3. Redeploy

## 🔄 Automatic Deployments

To enable automatic deployments:

1. Push your code to GitHub/GitLab/Bitbucket
2. Connect your repository in Vercel Dashboard
3. Every push to `main` branch will auto-deploy

## 📊 Post-Deployment

After deployment:

- ✅ Your site will be live at the provided URL
- ✅ Admin dashboard: `https://your-site.vercel.app/admin`
- ✅ Analytics API: `https://your-site.vercel.app/api/analytics`

## 🛠️ Troubleshooting

**Build Errors:**
- Check build logs in Vercel Dashboard
- Ensure all dependencies are in `package.json`
- Verify Node.js version (Vercel uses Node 20.x by default)

**Image Issues:**
- Make sure images are in `public/` folder
- Check `next.config.ts` for image domain configurations

**Environment Issues:**
- Add any required environment variables in Vercel Dashboard
- Redeploy after adding variables

## 📱 Custom Domain (Optional)

1. Go to Vercel Dashboard → Your Project → Settings → Domains
2. Add your custom domain
3. Follow DNS configuration instructions

