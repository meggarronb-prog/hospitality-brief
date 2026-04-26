# Hospitality Intelligence Brief — Setup Guide

A weekly intelligence briefing tool for the Ecommerce Hospitality sector. Deployed on Vercel — free hosting, no server to manage, shareable via URL.

---

## What you need before starting

- [ ] A **GitHub account** — free at github.com
- [ ] A **Vercel account** — free at vercel.com (sign up with your GitHub account)
- [ ] An **Anthropic API key** — get one at console.anthropic.com

The whole setup takes about 20–30 minutes.

---

## Step 1 — Put the code on GitHub

GitHub is where your code lives. Vercel reads it from there.

1. Go to **github.com** and sign in
2. Click the **+** icon (top right) → **New repository**
3. Name it `hospitality-brief`
4. Leave everything else as default → click **Create repository**
5. You'll see a page with setup instructions — ignore them for now

Now upload the files:

6. Click **uploading an existing file** (small link near the top)
7. Drag the entire contents of this zip into the upload area:
   ```
   public/
     index.html
   api/
     generate.js
   package.json
   vercel.json
   README.md
   ```
8. Scroll down → click **Commit changes**

Your code is now on GitHub.

---

## Step 2 — Deploy on Vercel

1. Go to **vercel.com** and sign in with your GitHub account
2. Click **Add New → Project**
3. Under "Import Git Repository", find `hospitality-brief` and click **Import**
4. Leave all settings as default (Vercel auto-detects everything)
5. Click **Deploy**

Vercel will build and deploy in about 60 seconds. You'll get a URL like:
```
https://hospitality-brief-yourname.vercel.app
```

The app is now live — but it won't generate reports yet because it needs your API key.

---

## Step 3 — Add your Anthropic API key

The API key lives on Vercel's servers as an environment variable. Users of the app never see it.

1. In Vercel, go to your project → **Settings** tab
2. Click **Environment Variables** in the left menu
3. Add a new variable:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** your key from console.anthropic.com (starts with `sk-ant-...`)
   - **Environment:** tick all three (Production, Preview, Development)
4. Click **Save**
5. Go to **Deployments** tab → click the three dots on the latest deployment → **Redeploy**

The app is now fully live.

---

## Step 4 — Share it

Send the Vercel URL to anyone who needs access. They open it in any browser — no login, no install, no account needed.

If you want to restrict access to specific people only, go to Vercel → Settings → **Deployment Protection** and enable **Vercel Authentication** (free on Hobby plan).

---

## Costs

| Item | Cost |
|------|------|
| Vercel hosting | Free (Hobby plan) |
| Anthropic API per report | ~£0.01–0.03 (Snapshot) / £0.03–0.08 (Deep Dive) |
| Monthly estimate (4 reports) | Under £0.50 |

You can monitor usage and set spending limits at **console.anthropic.com**.

---

## Updating the app

If you want to change the app in future (e.g. add a new sector):

1. Edit the file locally
2. Go to your GitHub repo → navigate to the file → click the pencil icon → paste updated code → commit
3. Vercel automatically redeploys within about 60 seconds

---

## Troubleshooting

**"Could not generate report: Server error 500"**
→ Check your API key is correct in Vercel Environment Variables and that you redeployed after adding it.

**Report takes longer than 60 seconds and times out**
→ Switch to Snapshot depth — it uses fewer web searches. If it keeps happening, check the Vercel function logs under Deployments → your latest deployment → Functions.

**The page loads but nothing happens when I click Generate**
→ Open browser DevTools (F12) → Console tab — any errors there will point to the cause.

---

## Project structure (for reference)

```
hospitality-brief/
├── public/
│   └── index.html        ← the frontend app
├── api/
│   └── generate.js       ← serverless function (proxies Anthropic API)
├── package.json          ← tells Vercel to use Node 18
├── vercel.json           ← sets 60s timeout and routing rules
└── README.md             ← this file
```
