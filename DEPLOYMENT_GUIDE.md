# How to Deploy Impact LTD Website

## Option 1: Netlify (Easiest - Recommended)

### Steps:
1. **Go to [netlify.com](https://www.netlify.com)** and sign up for a free account
2. **Drag and Drop Method:**
   - Log into Netlify
   - Drag your entire `/Users/yael/FGO` folder onto the Netlify dashboard
   - Your site will be live instantly with a URL like `impact-ltd-123.netlify.app`

3. **Or use Netlify CLI:**
   ```bash
   # Install Netlify CLI (if you have Node.js)
   npm install -g netlify-cli
   
   # Login
   netlify login
   
   # Deploy
   cd /Users/yael/FGO
   netlify deploy --prod
   ```

### Custom Domain:
- In Netlify dashboard, go to Site settings → Domain management
- Add your custom domain (if you have one)
- Or buy a domain through Netlify

---

## Option 2: GitHub Pages (Free)

### Steps:
1. **Create a GitHub account** at [github.com](https://github.com)
2. **Create a new repository:**
   - Click "New repository"
   - Name it (e.g., `impact-ltd-website`)
   - Make it public
   - Don't initialize with README

3. **Upload your files:**
   ```bash
   cd /Users/yael/FGO
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/impact-ltd-website.git
   git push -u origin main
   ```

4. **Enable GitHub Pages:**
   - Go to your repository on GitHub
   - Settings → Pages
   - Source: Deploy from a branch
   - Branch: main, folder: / (root)
   - Your site will be at: `https://YOUR_USERNAME.github.io/impact-ltd-website`

---

## Option 3: Vercel (Free)

### Steps:
1. **Go to [vercel.com](https://vercel.com)** and sign up
2. **Import your project:**
   - Click "Add New Project"
   - Connect to GitHub (or drag and drop)
   - Select your repository
   - Deploy!

---

## Option 4: Traditional Web Hosting

If you prefer traditional hosting (like Bluehost, HostGator, etc.):

1. **Buy hosting** and a domain name
2. **Upload files via FTP:**
   - Use FileZilla or similar FTP client
   - Upload `index.html` and `styles.css` to the `public_html` folder
   - Your site will be live at your domain

---

## Getting a Custom Domain

1. **Buy a domain** from:
   - Namecheap.com
   - Google Domains
   - GoDaddy
   - Or through Netlify/Vercel

2. **Connect it to your hosting:**
   - Follow your hosting provider's DNS instructions
   - Usually involves adding A records or CNAME records

---

## Recommended: Netlify (Easiest)

**Why Netlify:**
- ✅ Free forever
- ✅ Drag and drop deployment
- ✅ Automatic HTTPS
- ✅ Free custom domain support
- ✅ Fast CDN
- ✅ No technical knowledge needed

**Quick Start:**
1. Go to netlify.com
2. Sign up (free)
3. Drag your FGO folder onto the dashboard
4. Done! Your site is live.

---

## Need Help?

If you need help with any step, let me know and I can guide you through it!

