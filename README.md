# Birdr static site

A 4-file static site that hosts the privacy policy, support page, and
a small landing page. Drop into any static host:

- `index.html` — landing page with feature highlights
- `privacy.html` — full privacy policy (auto-generated from `../PRIVACY.md`)
- `support.html` — support / FAQ (auto-generated from `../SUPPORT.md`)
- `style.css` — shared styles

Total bundle: under 25 KB.

---

## Deploy options (pick one)

### Option A — GitHub Pages (free, easiest)

```bash
cd site
git init && git add . && git commit -m "Birdr static site"
git branch -M main
git remote add origin git@github.com:YOURUSER/birdr-site.git
git push -u origin main
```

Then in the GitHub repo: Settings → Pages → Source: `main` / `/`
(root) → Save.

URLs become:
- `https://YOURUSER.github.io/birdr-site/` — landing
- `https://YOURUSER.github.io/birdr-site/privacy.html`
- `https://YOURUSER.github.io/birdr-site/support.html`

Add a custom domain (e.g., `birdr.app`) under Settings → Pages →
Custom domain.

### Option B — Cloudflare Pages (free, faster CDN)

1. Push the repo as in Option A.
2. <https://pages.cloudflare.com/> → Create a project → connect the
   repo → root directory `/` → no build command, output dir `/`.

### Option C — Vercel (free, also fast)

```bash
cd site
npx vercel --prod
```

Follow the prompts.

### Option D — Drop into any web host

Upload the four files via FTP/SFTP. Done.

---

## Updating the content

When you edit `../PRIVACY.md` or `../SUPPORT.md`, regenerate the HTML
versions:

```bash
cd /path/to/Birdr
python3 -c "
import markdown
from pathlib import Path
ROOT = Path('.')
SITE = ROOT / 'site'
md = markdown.Markdown(extensions=['tables', 'fenced_code', 'attr_list'])
template = (SITE / 'support.html').read_text().split('<main>')[0] + '<main>{body}</main>' + (SITE / 'support.html').read_text().rsplit('</main>', 1)[1]
for src, dst in [('PRIVACY.md', 'privacy.html'), ('SUPPORT.md', 'support.html')]:
    md.reset()
    body = md.convert((ROOT / src).read_text())
    (SITE / dst).write_text(template.format(body=body))
"
```

Or just edit the HTML files directly.

---

## Updating `app.json`

Once the site is hosted, update `app/app.json` → `extra.privacyUrl`
and `extra.supportUrl` to the live URLs.
