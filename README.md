# NDUBCC ID Card Forge — Deploy to Vercel

This folder contains the complete, standalone NDUBCC ID Card Forge.  
Zero backend. Zero dependencies. Just open or deploy.

## ⚡ Open Locally (Right Now)
Just double-click `index.html` — opens in any browser, works fully offline.

## 🚀 Deploy to Vercel (3 Steps)

### Option A — Vercel CLI (Fastest)
```bash
# 1. Install Vercel CLI (only once)
npm install -g vercel

# 2. Go to this folder
cd d:\Ndubcc\system\ndubcc-forge-vercel

# 3. Deploy
vercel --prod
```
Follow the prompts: create new project → deploy.  
You'll get a URL like `https://ndubcc-forge.vercel.app`.

---

### Option B — Vercel Website (No Code)
1. Go to **https://vercel.com** → Sign up / Log in
2. Click **"Add New" → "Project"**
3. Choose **"Import" → drag & drop this folder**  
   *(or push to GitHub first and connect the repo)*
4. Click **Deploy** — done in ~30 seconds

---

### Option C — Netlify Drop (Even Easier)
1. Go to **https://app.netlify.com/drop**
2. Drag & drop the entire `ndubcc-forge-vercel` folder onto the page
3. Get a live URL instantly — no account needed

---

## What's Inside
| File | Purpose |
|---|---|
| `index.html` | Full ID Card Forge (Vue.js + jsPDF + JSZip, all CDN) |
| `vercel.json` | Routing config + CORS headers for canvas image loading |

## Features Available After Deploy
- ✅ Add / Edit / Delete members (stored in browser localStorage)
- ✅ WYSIWYG card preview with drag-and-drop field calibration
- ✅ Upload custom card template background
- ✅ Photo upload with crop tool
- ✅ Download single card as 300 DPI PNG
- ✅ Download single card as vector PDF
- ✅ Compile A4 sheet (5/8/10 cards) with cut guides
- ✅ Bulk ZIP download pack
- ✅ JSON backup import/export
