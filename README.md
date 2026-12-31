# sionque.in

Static website for **Sionque**, an independent Android app label
(Waller, Lectro, Dazzle Launcher, Labroxy, Extension Box).

Single self-contained `index.html` — inline CSS/JS, inline SVG icons,
no external CDNs, fonts, or images. Works offline and on GitHub Pages as-is.

## GitHub Pages setup

1. Push this folder's contents to the root of a GitHub repo
   (e.g. `Pankaj-Meharchandani/sionque.in`).
2. Repo **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: `main`, folder: `/ (root)`
   - Custom domain: `sionque.in` (the `CNAME` file in this repo already
     declares it — keep it, GitHub reads it on every deploy).
3. After DNS propagates (below), tick **Enforce HTTPS** in the same
   Pages settings. GitHub provisions the Let's Encrypt certificate
   automatically once the domain verifies.

## DNS records (at your registrar / DNS host for sionque.in)

Apex domain `sionque.in` — four A records pointing at GitHub Pages:

| Type | Host | Value           |
|------|------|-----------------|
| A    | @    | 185.199.108.153 |
| A    | @    | 185.199.109.153 |
| A    | @    | 185.199.110.153 |
| A    | @    | 185.199.111.153 |

`www` subdomain — one CNAME record:

| Type  | Host | Value                          |
|-------|------|--------------------------------|
| CNAME | www  | pankaj-meharchandani.github.io |

Notes:

- Remove any existing A/AAAA/CNAME records for `@` and `www` that point
  elsewhere (e.g. registrar parking pages), or they will conflict.
- DNS changes can take from a few minutes up to ~24 hours to propagate.
- Verify with: `dig sionque.in +short` (should list the four IPs above)
  and `dig www.sionque.in +short` (should resolve via the github.io host).
- Do not delete the `CNAME` file from the repo — without it, GitHub Pages
  drops the custom domain on the next deploy.
