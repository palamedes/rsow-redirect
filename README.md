# rsow-redirect

Tiny GitHub Pages site that redirects `rsow.com` (and any path under it) to
`https://randomstringofwords.com`. Exists because Namecheap's URL Forwarding
service is HTTP-only — browsers using HTTPS-first hit a connection timeout.

GitHub Pages provides Let's Encrypt for the custom domain, so HTTPS works.

## How it works

- `index.html` does a JS `location.replace` (preserves path/query/hash) plus
  a meta-refresh fallback for no-JS clients.
- `404.html` is a copy of `index.html`, so any unknown path under `rsow.com`
  also triggers the same redirect instead of a GitHub 404 page.
- `CNAME` binds the site to `rsow.com` for GitHub Pages.

## DNS (set at Namecheap)

Apex `rsow.com` A records → GitHub Pages IPs:

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

Optional `www.rsow.com` CNAME → `palamedes.github.io`
