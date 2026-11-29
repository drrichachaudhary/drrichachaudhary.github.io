# richachaudhary.com: personal academic website

A static site (one `index.html` + `assets/`) hosted free on GitHub Pages.

## 1. Put it on GitHub (about 10 minutes, no coding)
1. Create a free account at https://github.com. Pick a short username, e.g. `richachaudhary` (if it's free).
2. Click **+ → New repository**. Name it exactly `<your-username>.github.io` (e.g. `richachaudhary.github.io`). Set to **Public** → **Create repository**.
3. Click **uploading an existing file**, drag in everything from this folder (`index.html`, `assets/`, `CNAME`, `.nojekyll`, `README.md`) → **Commit changes**.
   - Hidden file `.nojekyll`: if your computer hides it, skip it; the site still works.
   - **Leave `CNAME` out until you've bought the domain** (step 2), otherwise the site tries to redirect to a domain you don't own yet.
4. Go to **Settings → Pages**. Under *Build and deployment*, Source = **Deploy from a branch**, Branch = **main / (root)** → Save.
5. After 1–2 minutes the site is live at `https://<your-username>.github.io`.

## 2. Buy the domain
Cheapest honest option: **Cloudflare Registrar** (sells at wholesale cost, same price every renewal, free WHOIS privacy).
Easier for beginners at nearly the same price: **Porkbun**.

1. Search `richachaudhary.com`, buy it for 1 year, and switch on **auto-renew**.
2. Avoid add-ons (email hosting, "SSL", website builders): you don't need them.

## 3. Connect domain → GitHub
At the registrar's DNS page add:

| Type  | Name | Value |
|-------|------|-------|
| A     | @    | 185.199.108.153 |
| A     | @    | 185.199.109.153 |
| A     | @    | 185.199.110.153 |
| A     | @    | 185.199.111.153 |
| CNAME | www  | `<your-username>.github.io` |

On Cloudflare, set these records to **DNS only** (grey cloud), not proxied.

Then on GitHub: **Settings → Pages → Custom domain** → type `richachaudhary.com` → Save (this creates the `CNAME` file). Wait for the DNS check (minutes to a few hours), then tick **Enforce HTTPS**.

Also recommended: **Settings → Pages → verify your domain** (GitHub profile → Settings → Pages → Add a domain) so nobody else can claim it on GitHub.

## 4. Updating later
Open `index.html` on GitHub → pencil icon → edit text → **Commit changes**. The site updates within a minute.
- New paper: copy an existing `<li>…</li>` block in the full list and edit it.
- Citation count: update the "1,000+" stat once or twice a year.
- CV download: add a **public** CV (no phone number, no referee contacts) as `assets/CV_Richa_Chaudhary.pdf`, then remove the `<!--` and `-->` around the "Download CV" button.

## 5. Make Google find it
- Add the URL to Google Scholar, ORCID (Websites & social links), LinkedIn, your Chalmers staff page and email signature.
- Optional: Google Search Console → add property → submit the URL.
