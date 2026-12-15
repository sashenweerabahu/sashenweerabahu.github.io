# sashen.lk — GitHub Pages website

Portfolio website of **Sashen Weerabahu**: plain **HTML, CSS and JavaScript**, ready to host free on **GitHub Pages**.

| File | What it is |
|---|---|
| `index.html` | Homepage: hero with 3D portrait, about, experience, work, brands, skills, education, contact |
| `work.html` | Portfolio page with category filters |
| `brands/*.html` | One page per company |
| `404.html` | Page-not-found screen |
| `assets/css/site.css` | All styles |
| `assets/js/site.js` | All interactions (rotating titles, tabs, filters, animations, 3D tilt) |
| `assets/fonts/`, `assets/img/` | Fonts, portrait and icon |
| `CNAME` | Tells GitHub Pages to use **www.sashen.lk** |
| `.nojekyll` | Makes GitHub serve the files exactly as they are |
| `sitemap.xml`, `robots.txt` | For Google |

## Put it on GitHub Pages (about 10 minutes)

1. **Create the repository.** Sign in at github.com → **New repository** → name it `sashen-portfolio` → **Public** (free GitHub Pages needs a public repository) → **Create repository**.
2. **Upload the files.** On the new repository page, click **uploading an existing file**. Drag in **everything inside this folder**, so that `index.html` sits at the top level, not inside another folder. Click **Commit changes**.
   - `.nojekyll` is a hidden file; on Mac press `Cmd + Shift + .` in Finder to see it. If it gets missed, click **Add file → Create new file**, name it `.nojekyll`, leave it empty and commit.
3. **Turn on Pages.** Repository → **Settings → Pages** → under *Build and deployment* choose **Deploy from a branch** → Branch **main** → folder **/ (root)** → **Save**.
4. **Wait 1–2 minutes.** The page shows the address, e.g. `https://YOUR-USERNAME.github.io/sashen-portfolio/`.

## Connect www.sashen.lk

1. In **Settings → Pages → Custom domain**, enter `www.sashen.lk` and click **Save** (the included `CNAME` file already contains it).
2. At **domains.lk → My Account → your domain → DNS**, add these records (or add them at whichever DNS service your name servers point to):

   | Type | Name | Value |
   |---|---|---|
   | CNAME | `www` | `YOUR-USERNAME.github.io` |
   | A | `@` | `185.199.108.153` |
   | A | `@` | `185.199.109.153` |
   | A | `@` | `185.199.110.153` |
   | A | `@` | `185.199.111.153` |

   Check the current IP addresses in GitHub's guide: https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site
3. When GitHub shows the domain is verified (minutes to 48 hours), tick **Enforce HTTPS**.

## Updating the site later
Edit a file on GitHub (pencil icon) or upload a new version, then commit. The site updates in about a minute. To add a portfolio project, copy one of the cards in `work.html` and change the image, title and text, and upload the image into `assets/img/`.

## What this version can't do
GitHub Pages only serves plain files, so there's no admin dashboard and no database. The contact form opens the visitor's email app instead of saving to an inbox. For the admin dashboard, host the PHP + MySQL version on PHP hosting instead.
