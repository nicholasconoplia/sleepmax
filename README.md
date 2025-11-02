# SleepMax Website

Simple website containing Privacy Policy and Support pages for SleepMax app.

## Files

- `index.html` - Privacy Policy page
- `support.html` - Support page with FAQs and contact information
- `styles.css` - Stylesheet for both pages
- `README.md` - This file

## Features

- ✅ Privacy Policy with comprehensive data collection information
- ✅ Support page with FAQs and contact email
- ✅ Medical disclaimers included
- ✅ No HealthKit references
- ✅ Responsive design for mobile and desktop
- ✅ Clean, modern UI

## Support Email

All support inquiries: **canvohelp@gmail.com**

## URLs

After deployment:
- Privacy Policy: `https://yourdomain.com/index.html` or `https://yourdomain.com/`
- Support: `https://yourdomain.com/support.html`

## Deployment Instructions

### Step 1: Push to GitHub

The repository has been initialized and is ready to push. Follow these steps:

1. **Create a new repository on GitHub:**
   - Go to [github.com](https://github.com) and sign in
   - Click the "+" icon in the top right and select "New repository"
   - Name it (e.g., `sleepmax-website` or `sleepwebsite`)
   - Choose Public or Private
   - **DO NOT** initialize with README, .gitignore, or license (we already have these)
   - Click "Create repository"

2. **Push your code to GitHub:**
   ```bash
   # Add the remote repository (replace YOUR_USERNAME and REPO_NAME)
   git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git
   
   # Push to GitHub
   git push -u origin main
   ```
   
   Or if you prefer SSH:
   ```bash
   git remote add origin git@github.com:YOUR_USERNAME/REPO_NAME.git
   git push -u origin main
   ```

### Step 2: Deploy to Vercel

1. **Go to Vercel:**
   - Visit [vercel.com](https://vercel.com)
   - Sign in with your GitHub account (recommended for easy integration)

2. **Import your GitHub repository:**
   - Click "Add New..." → "Project"
   - Select "Import Git Repository"
   - Find and select your `sleepmax-website` repository
   - Click "Import"

3. **Configure deployment:**
   - Framework Preset: **Other** (or leave as default)
   - Root Directory: `./` (default)
   - Build Command: Leave empty (static site)
   - Output Directory: Leave empty or `./`
   - Install Command: Leave empty

4. **Deploy:**
   - Click "Deploy"
   - Vercel will automatically deploy your site
   - You'll get a URL like: `https://your-repo-name.vercel.app`

5. **Automatic deployments:**
   - Any future pushes to the `main` branch will automatically trigger a new deployment
   - Vercel will update your site automatically

### Optional: Custom Domain

1. In your Vercel project, go to Settings → Domains
2. Add your custom domain (e.g., `sleepmax.app`)
3. Follow Vercel's DNS configuration instructions
4. Your site will be available on your custom domain

### Other Deployment Options

- **GitHub Pages:** Enable in repository Settings → Pages, select main branch
- **Netlify:** Drag and drop the folder or connect your GitHub repo

## Testing Locally

1. Open `index.html` in a web browser
2. Or use a local server:
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Node.js (if you have http-server installed)
   npx http-server
   
   # Then visit: http://localhost:8000
   ```

## Customization

- Update colors in `styles.css` (CSS variables at the top)
- Modify content in HTML files as needed
- Support email is: `canvohelp@gmail.com` (found in both HTML files)

## Notes

- No backend required - pure HTML/CSS/JS
- Works offline (after first load)
- Mobile-responsive design
- Medical disclaimers included on both pages

