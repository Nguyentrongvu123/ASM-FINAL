# GitHub Pages Deployment Guide for ElectroHub

## Quick Start Guide

This guide will walk you through deploying ElectroHub to GitHub Pages in just a few steps.

### Prerequisites
Before you start, make sure you have:
- A GitHub account (create one at https://github.com if you don't have one)
- Git installed on your computer (download from https://git-scm.com)
- All HTML files from this project

### Step 1: Create a GitHub Repository

1. Go to https://github.com/new
2. Fill in the repository details:
   - **Repository name**: `electrohub` (or any name you prefer)
   - **Description**: "Premium Electronics Sales Website"
   - **Public**: Make sure this is selected
3. Leave other options as default
4. Click **"Create repository"**

### Step 2: Prepare Your Local Repository

Open your terminal/command prompt and navigate to the project directory:

```bash
# Navigate to your project folder
cd "C:\Users\nguye\Downloads\ASM FINAL"

# Initialize git repository
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: ElectroHub website"
```

### Step 3: Connect to GitHub and Push

```bash
# Add remote repository (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/electrohub.git

# Rename branch to main (if needed)
git branch -M main

# Push to GitHub
git push -u origin main
```

### Step 4: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on **Settings** (top menu)
3. In the left sidebar, click **Pages**
4. Under "Build and deployment":
   - Select **Source**: "Deploy from a branch"
   - Select **Branch**: "main" and folder "/" (root)
   - Click **Save**

### Step 5: Access Your Website

Within 2-5 minutes, your website will be live at:

```
https://YOUR_USERNAME.github.io/electrohub/
```

Replace `YOUR_USERNAME` with your actual GitHub username.

## Troubleshooting

### Issue: Pages not publishing
- **Solution**: Check that the repository is public (Settings → Change visibility)
- Wait 5-10 minutes for the build to complete
- Check the "Actions" tab for deployment status

### Issue: 404 page not found
- **Solution**: Make sure `index.html` is in the root directory
- Check that you selected the correct branch and folder in GitHub Pages settings

### Issue: Styles or scripts not loading
- **Solution**: This website uses CDN links, so styling should work
- Try hard-refreshing your browser (Ctrl+Shift+R)
- Check browser console (F12) for any errors

## Making Updates

After initial deployment, to push updates:

```bash
# Make your changes to files

# Stage changes
git add .

# Commit with message
git commit -m "Description of changes"

# Push to GitHub
git push origin main
```

GitHub Pages will automatically rebuild your site within a few minutes.

## Custom Domain (Optional)

To use a custom domain:

1. Go to your repository Settings → Pages
2. Under "Custom domain", enter your domain name
3. Follow the DNS setup instructions from your domain provider

## Accessing Your Site Offline

To test the website locally before deployment:

1. Simply open any HTML file in your browser
2. Navigation between pages will work normally
3. All functionality uses localStorage (browser storage)

Note: Some features may not work if you open files directly due to browser security. For development, use:
```bash
# Python 3.x
python -m http.server

# Python 2.x
python -m SimpleHTTPServer

# Node.js (if installed)
npx http-server
```

Then visit `http://localhost:8000`

## GitHub Repository URL

After deployment, your repository will be at:
```
https://github.com/YOUR_USERNAME/electrohub
```

## Website Features Available After Deployment

✅ Register new accounts
✅ Login to accounts
✅ Browse products
✅ Add items to cart
✅ Manage shopping cart
✅ View user profile
✅ Submit contact forms
✅ All data persists locally on your browser

## Support & Help

- GitHub Pages Documentation: https://pages.github.com
- Git Documentation: https://git-scm.com/doc
- GitHub Help: https://docs.github.com/en

## Important Notes

- This website uses **localStorage** for data storage
- Data is stored locally on each user's browser
- Each browser has separate data (no central server)
- Data persists between sessions for the same browser
- Clearing browser data/cache will clear all stored information
- Multiple users accessing the site will have separate logins

Enjoy your ElectroHub website!
