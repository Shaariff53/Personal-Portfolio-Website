# 🚀 Deployment Guide

## How to Deploy Your Portfolio Website

This guide covers multiple ways to host your portfolio online.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [GitHub Pages (Free & Recommended)](#github-pages-free--recommended)
3. [Netlify (Free & Easy)](#netlify-free--easy)
4. [Vercel (Free & Fast)](#vercel-free--fast)
5. [Traditional Hosting](#traditional-hosting)
6. [Custom Domain Setup](#custom-domain-setup)
7. [Deployment Checklist](#deployment-checklist)

---

## Prerequisites

- Git installed and configured
- GitHub account (free)
- Repository pushed to GitHub

### Check if Git is installed
```bash
git --version
```

### If not installed
- Windows: Download from [git-scm.com](https://git-scm.com)
- Mac: `brew install git`
- Linux: `sudo apt-get install git`

---

## GitHub Pages (Free & Recommended)

### What is GitHub Pages?
- Free hosting directly from GitHub
- Supports static sites (perfect for your portfolio)
- Free subdomain: `username.github.io`
- Supports custom domains

### Setup Steps

#### Step 1: Prepare Your Repository
Your folder structure should already be set up correctly:
```
portfolio/
├── src/
│   ├── index.html
│   ├── styles.css
│   └── assets/
├── docs/
├── README.md
└── LICENSE
```

#### Step 2: Configure GitHub Pages

1. **Go to your repository settings**
   - Navigate to: `https://github.com/Shaariff53/portfolio/settings`

2. **Find "Pages" in the left sidebar**
   - Click on "Pages"

3. **Set up publishing source**
   - **Source**: Select `Deploy from a branch`
   - **Branch**: Select `main` (or your primary branch)
   - **Folder**: Select `/ (root)` if index.html is in root, OR `/src` if in src folder
   - **Click "Save"**

4. **Wait for deployment**
   - GitHub will automatically build and deploy
   - Check deployment status in "Actions" tab
   - Your site will be live at: `https://Shaariff53.github.io/portfolio`

#### Step 3: View Your Live Portfolio
- Wait 1-5 minutes for deployment
- Visit: `https://Shaariff53.github.io/portfolio`
- Share the link with others!

### Important Notes
- Make sure `index.html` is in the root or `/src` folder
- If in `/src` folder, set the folder to `/src` in settings
- Any pushes to main branch will auto-deploy
- No build process needed (static site)

---

## Netlify (Free & Easy)

### Advantages
- Very easy setup
- Fast global CDN
- Better interface than GitHub Pages
- Automatic deployments

### Step-by-Step Guide

#### Step 1: Connect GitHub to Netlify

1. **Go to [netlify.com](https://netlify.com)**
2. **Click "Sign up"** and choose "GitHub"
3. **Authorize Netlify** to access your GitHub repositories

#### Step 2: Deploy Your Repository

1. **Click "Add new site"** → **"Import an existing project"**
2. **Select GitHub** as your git provider
3. **Choose your portfolio repository**
4. **Configure build settings**:
   - **Base directory**: Leave empty or set to `src`
   - **Build command**: Leave empty (no build needed)
   - **Publish directory**: Set to `src` (where index.html is)

5. **Click "Deploy site"**
6. **Wait for deployment** (usually 1-2 minutes)

#### Step 3: Access Your Site
- Netlify generates a unique URL like: `https://xxxxx-xxx.netlify.app`
- View your live portfolio!

#### Step 4: Custom Domain (Optional)
1. In Netlify dashboard, go to **Domain management**
2. **Add custom domain**
3. Update your domain's DNS records
4. Get free SSL certificate automatically

### Automatic Deployments
- Push changes to GitHub
- Netlify automatically rebuilds and deploys
- No manual steps needed!

---

## Vercel (Free & Fast)

### Advantages
- Extremely fast global CDN
- Next.js friendly (for future upgrades)
- Excellent performance
- Easy deployment

### Setup Process

#### Step 1: Sign Up
1. Go to [vercel.com](https://vercel.com)
2. Click **"Sign Up"** → Choose **"Continue with GitHub"**
3. Authorize Vercel

#### Step 2: Import Project

1. **Click "Add New..."** → **"Project"**
2. **Import Git Repository**
3. **Select your portfolio repository**
4. **Configure project**:
   - **Framework**: Select "Other" or leave blank
   - **Root Directory**: Set to `src`
   - **Build Command**: Leave empty
   - **Install Command**: Leave empty

5. **Click "Deploy"**
6. **Wait for deployment** (usually < 1 minute)

#### Step 3: Launch
- Your site is live at a Vercel URL
- Set custom domain in settings

---

## Traditional Hosting

### Using cPanel (GoDaddy, Hostinger, etc.)

#### Step 1: Upload Files

1. **Access File Manager** via cPanel
2. **Navigate to `public_html`** folder
3. **Upload all files**:
   - Upload entire `src` folder contents
   - Make sure `index.html` is at root level
   - Include all images in `assets` folder

#### Step 2: Configure

1. **Index File Settings**
   - Set `index.html` as default index file
   - Most hosts do this automatically

2. **Test your site**
   - Visit your domain
   - Check that all images load
   - Test navigation and forms

#### Step 3: SSL Certificate

1. **Enable HTTPS**
   - Most hosts provide free SSL via cPanel
   - Search for "SSL/TLS" in cPanel
   - Follow installation instructions

---

## Custom Domain Setup

### Using a Custom Domain

#### Option 1: GitHub Pages + Custom Domain

1. **Buy domain** (Namecheap, GoDaddy, Google Domains, etc.)
2. **In GitHub Settings** → **Pages**
3. **Add custom domain**: `yourdomain.com`
4. **Update DNS records** at your domain registrar:
   ```
   Type: A
   Name: @
   Value: 185.199.108.153
           185.199.109.153
           185.199.110.153
           185.199.111.153
   ```
5. **Enable HTTPS** (automatic after DNS propagates)

#### Option 2: Netlify + Custom Domain

1. **Go to Netlify Domain Settings**
2. **Add custom domain**
3. **Update DNS** at your registrar
4. **SSL** certificate is automatic

#### Option 3: Vercel + Custom Domain

1. **In Vercel Project Settings**
2. **Domains**
3. **Add Domain**
4. **Update DNS** records
5. **HTTPS** is free and automatic

---

## Deployment Checklist

### Before Deploying

- [ ] All files are in correct folders
- [ ] Images load correctly locally
- [ ] Links work properly
- [ ] Contact form is configured with correct Web3Forms key
- [ ] Mobile responsiveness tested
- [ ] All typos checked
- [ ] Browser compatibility verified

### Deployment Steps

- [ ] Push latest changes to GitHub
- [ ] Verify repository is public (for GitHub Pages)
- [ ] Configure hosting platform (GitHub Pages/Netlify/Vercel)
- [ ] Wait for automatic deployment
- [ ] Test live website
- [ ] Share URL with friends/network

### After Deployment

- [ ] Monitor website performance
- [ ] Check analytics (optional)
- [ ] Update portfolio with new projects
- [ ] Maintain the repository
- [ ] Keep content fresh

---

## Updating Your Live Portfolio

### Make Changes Locally

1. **Edit files** in your local repository
2. **Test changes** by opening in browser
3. **Commit changes**:
   ```bash
   git add .
   git commit -m "Update portfolio - add new project"
   ```
4. **Push to GitHub**:
   ```bash
   git push origin main
   ```

### Automatic Deployment
- GitHub Pages: Updates in 1-5 minutes
- Netlify: Updates in 1-2 minutes
- Vercel: Updates in < 1 minute
- No manual deployment needed!

---

## Troubleshooting

### Problem: Images not loading on live site

**Solution**:
- Check image paths in HTML
- Ensure images are in `assets/images/` folder
- Use relative paths: `assets/images/filename.png`

### Problem: Styles not applying

**Solution**:
- Check CSS file path in HTML
- Ensure CSS is in same folder as HTML or correct subfolder
- Clear browser cache: Ctrl+Shift+R (Cmd+Shift+R on Mac)

### Problem: Contact form not working

**Solution**:
- Verify Web3Forms access key is correct
- Check network tab in browser DevTools
- Ensure form is properly submitted

### Problem: Domain not pointing to site

**Solution**:
- Wait 24-48 hours for DNS propagation
- Use [DNS Checker](https://dnschecker.org) to verify
- Check DNS records are entered correctly
- Contact your domain registrar if issues persist

---

## Performance Tips

### Optimize Images
```html
<!-- Before -->
<img src="image.png" alt="description">

<!-- After (with width specified) -->
<img src="image.png" alt="description" width="400">
```

### Minimize CSS
- Remove unused styles
- Combine similar rules
- Use shorthand properties

### Leverage Browser Caching
- Most hosting automatically enables this
- Add meta tags for cache control

### Use CDN
- GitHub Pages, Netlify, Vercel all use global CDN
- Ensures fast loading worldwide

---

## Domain Recommendations

### Budget Options
- **Google Domains** - Easy integration, reliable
- **Namecheap** - Affordable, good support
- **porkbun** - Cheap, good interface

### Premium Options
- **GoDaddy** - Full hosting packages
- **Hostinger** - Combined hosting + domain

### Free Subdomains
- GitHub Pages: `username.github.io`
- Netlify: `sitename.netlify.app`
- Vercel: `sitename.vercel.app`

---

## Getting Help

If you encounter issues:

1. **Check platform documentation**
   - [GitHub Pages Docs](https://docs.github.com/en/pages)
   - [Netlify Docs](https://docs.netlify.com)
   - [Vercel Docs](https://vercel.com/docs)

2. **Common issues forum**
   - Stack Overflow
   - GitHub Discussions
   - Platform community forums

3. **Contact support**
   - Most platforms offer email support
   - Netlify and Vercel have live chat

---

**Last Updated**: May 24, 2025  
**Version**: 1.0.0

---

## Next Steps

1. ✅ Choose your hosting platform
2. ✅ Follow the setup steps
3. ✅ Deploy your portfolio
4. ✅ Share with your network!

Good luck! 🎉
