# Quick Deployment Guide - Get Your Portfolio Live in Minutes!

## Easiest Option: Vercel (Recommended)

### Step 1: Deploy via Vercel
```bash
cd portfolio-website
vercel login
vercel --prod
```

Follow the prompts:
- Set up and deploy? **Yes**
- Which scope? Select your account
- Link to existing project? **No**
- What's your project's name? **portfolio** (or any name you want)
- In which directory is your code located? **./** (press Enter)

Your site will be live at: `https://your-project-name.vercel.app`

---

## Alternative Option 1: Netlify

### Via Web Interface (No CLI needed)
1. Go to https://app.netlify.com/drop
2. Drag and drop the `portfolio-website` folder
3. Your site is live at: `https://random-name.netlify.app`
4. You can customize the subdomain in Netlify settings

### Via CLI
```bash
npm install -g netlify-cli
cd portfolio-website
netlify deploy --prod
```

---

## Alternative Option 2: GitHub Pages

### Steps:
1. Create a GitHub account if you don't have one
2. Create a new repository named `yourusername.github.io`
3. Push your portfolio files:
```bash
cd portfolio-website
git init
git add .
git commit -m "Initial portfolio commit"
git branch -M main
git remote add origin https://github.com/yourusername/yourusername.github.io.git
git push -u origin main
```
4. Your site will be live at: `https://yourusername.github.io`

---

## Alternative Option 3: Surge.sh (Super Fast)

```bash
npm install -g surge
cd portfolio-website
surge
```

Follow prompts to get a free subdomain like: `your-name.surge.sh`

---

## Free Custom Domain Options

### After deploying, you can get a custom domain:

1. **Free Subdomains (Already included with hosting)**
   - Vercel: `yourname.vercel.app`
   - Netlify: `yourname.netlify.app`
   - GitHub Pages: `username.github.io`
   - Surge: `yourname.surge.sh`

2. **Free Domain Names (if you want .com, .net, etc.)**
   - **Freenom** (https://freenom.com) - Free domains: .tk, .ml, .ga, .cf, .gq
   - **DuckDNS** (https://duckdns.org) - Free subdomain
   - **is-a.dev** (https://is-a.dev) - Free .is-a.dev subdomain for developers

3. **Connect Custom Domain to Your Hosting**
   - After getting a domain, add it in your hosting provider's settings
   - For Vercel: Dashboard → Project → Settings → Domains
   - For Netlify: Site settings → Domain management → Add custom domain

---

## Next Steps After Deployment

1. **Customize your portfolio:**
   - Edit `index.html` with your name, bio, and projects
   - Update contact links (email, GitHub, LinkedIn)
   - Modify colors in `styles.css` if desired

2. **Redeploy after changes:**
   - Vercel: Run `vercel --prod` again
   - Netlify: `netlify deploy --prod`
   - GitHub Pages: `git push`

Your portfolio is ready to go live! 🚀
