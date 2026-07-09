# Sesel Market — Put It Online (GitHub → Host → Domain)

Three stages: push the code to GitHub (~5 min), connect to a host (~5 min, free), point a domain at it (~10 min + a few dollars/year). The deploy configs (`netlify.toml`, `vercel.json`) are already written — you only click buttons.

**Recommendation: Netlify.** Both are free and excellent; Netlify's flow is slightly simpler for a single-page site. Everything below covers both.

---

## Stage 1 — Push to GitHub

### Option A: No commands (easiest)

1. Sign up at https://github.com (free)
2. Click **+** (top right) → **New repository** → name it `sesel-market` → keep it **Public** → **Create repository**
3. On the new repo page, click **uploading an existing file**
4. Drag in ALL the files from this folder: `sesel-market.html`, `supabase-schema.sql`, `SETUP.md`, `DEPLOY.md`, `README.md`, `netlify.toml`, `vercel.json`, `.gitignore`
5. Click **Commit changes**

### Option B: Command line (if you have git installed)

Open a terminal in this folder and run:

```bash
git init
git add .
git commit -m "Sesel Market v1"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/sesel-market.git
git push -u origin main
```

(Replace `YOUR_USERNAME`. GitHub will prompt you to log in.)

From now on, updating the site = editing the file, uploading/pushing again. The host redeploys automatically within a minute.

---

## Stage 2 — Deploy

### Netlify (recommended)

1. Sign up at https://app.netlify.com with your GitHub account
2. **Add new project** → **Import an existing project** → **GitHub** → pick `sesel-market`
3. Build settings: leave everything default (the `netlify.toml` handles it) → **Deploy**
4. ~30 seconds later you have a live URL like `https://sesel-market.netlify.app` — the site loads at the root URL automatically
5. Optional: **Site configuration → Change site name** to get a nicer subdomain

### Vercel (equally fine)

1. Sign up at https://vercel.com with your GitHub account
2. **Add New → Project** → import `sesel-market`
3. Framework preset: **Other**. Leave build settings empty → **Deploy**
4. Live at `https://sesel-market.vercel.app` (the `vercel.json` maps the root URL to the site)

### ⚠️ After deploying — one Supabase setting

In Supabase: **Authentication → URL Configuration → Site URL** → set it to your live URL (e.g. `https://sesel-market.netlify.app`). This makes email-confirmation links and Google login redirect to your real site. Update it again when your custom domain is live.

---

## Stage 3 — Custom domain

### Buying one

- Registrars: **Namecheap**, **Cloudflare Registrar**, or **Porkbun** — a `.com` runs roughly $10–12/year. (Google Domains no longer exists — it was sold to Squarespace.)
- A Seychelles `.sc` domain looks great (`seselmarket.sc`) but costs ~$100+/year through .sc registrars — maybe later, once the site earns.
- Search your name, e.g. `seselmarket.com`, buy it, then find the **DNS settings / Manage DNS** page for the domain.

### DNS records — Netlify

First, in Netlify: **Domain management → Add a domain** → enter `yourdomain.com`. Then at your registrar add:

| Type | Host/Name | Value |
|---|---|---|
| A | `@` (or blank) | `75.2.60.5` |
| CNAME | `www` | `YOUR-SITE-NAME.netlify.app` |

(`YOUR-SITE-NAME` = the subdomain Netlify gave you.) Alternative: use "Netlify DNS" and just change your domain's nameservers to the ones Netlify shows — even simpler.

### DNS records — Vercel

First, in Vercel: **Project → Settings → Domains → Add** → enter `yourdomain.com`. Vercel then shows you the exact records — typically:

| Type | Host/Name | Value |
|---|---|---|
| A | `@` (or blank) | `76.76.21.21` |
| CNAME | `www` | `cname.vercel-dns.com` |

Use exactly what the Vercel dashboard shows (it sometimes assigns project-specific values).

### Both hosts

- DNS changes take minutes to a few hours (occasionally up to a day) to propagate
- HTTPS certificates are issued automatically and free — no action needed
- Set one version (`www` or non-`www`) as primary in the host's dashboard; the other redirects automatically

---

## Checklist

- [ ] GitHub repo created and files uploaded
- [ ] Netlify or Vercel connected → site live on free subdomain
- [ ] Supabase Site URL updated
- [ ] Domain bought
- [ ] A + CNAME records added
- [ ] Supabase Site URL updated again to the custom domain
- [ ] Test on your phone: sign up, post a listing, chat 🎉

Total running cost: domain (~$10/yr) + $0 hosting + $0 database until you have serious traffic.
