# git-pages

A static site server in the style of GitHub Pages or Codeberg Pages. Push to a repository on
your Forgejo (or Gitea/Gogs) instance and the site is published.

## Core features

- Publishes the `pages` branch of a repository when the forge sends a push webhook
- One site per repository, under a wildcard domain: `https://<user>.<pages-domain>/<repo>/`
- Custom domains, authorised by a DNS TXT record
- Archive uploads from CI (Forgejo Actions) for sites that need a build step
- Deduplicated on-disk storage; an update only transfers what changed

It serves static files only. Anything that needs a running process (Node.js, PHP, a WebSocket
server) has to be its own app.

## How sites map to repositories

With the app domain set to `pages.example.org` and the forge URL to `https://git.example.org`:

| URL | Repository | Branch |
|---|---|---|
| `https://alice.pages.example.org/blog/` | `git.example.org/alice/blog` | `pages` |
| `https://alice.pages.example.org/` | `git.example.org/alice/pages` | `pages` |

Repositories must be publicly cloneable; git-pages has no credentials for private ones. To
publish from a private repository, upload an archive from CI instead.

## Publishing a site

1. Commit the site (an `index.html` at the top level) to a branch named `pages` and push it.
2. In the repository on your forge, go to *Settings → Webhooks → Add webhook → Forgejo* and set:
   - **Target URL**: the site's own URL, e.g. `https://alice.pages.example.org/blog/`
   - **HTTP method**: `POST`, **content type**: `application/json`
   - **Trigger on**: push events
3. Push again, or press *Test delivery*. The site is live once the delivery returns `200`.

No secret is needed: git-pages only accepts a webhook whose repository matches the site URL,
and only for the `pages` branch.

## Configuration notes

> [!IMPORTANT]
> **The app domain is the base of a wildcard.** Sites are served on its subdomains, so
> `*.<app domain>` must reach Runtipi as well: a wildcard DNS record, or a wildcard public
> hostname on a Cloudflare Tunnel. Use a domain reserved for pages, not one shared with other
> apps.

- **TLS for the subdomains**: the app adds a Traefik router for `*.<app domain>` that uses
  Traefik's default certificate, because Runtipi's built-in resolver cannot issue wildcard
  certificates. Behind a Cloudflare Tunnel (with *No TLS Verify* on the origin) this needs
  nothing more, but note that Cloudflare's free certificate covers `*.example.org` and not
  `*.pages.example.org`; the latter needs Advanced Certificate Manager. Without a tunnel, give
  Traefik a wildcard certificate through a DNS-01 resolver.
- **Custom domains**: list them in the *Custom domains* field so Traefik routes them here, and
  for each one create a TXT record `_git-pages-repository.<domain>` whose value is the
  repository's clone URL, e.g. `https://git.example.org/alice/blog.git`. Then add the webhook
  with the target URL `https://<domain>/`.
- **Webhooks from a forge on the same server**: Forgejo refuses webhook deliveries to private
  addresses by default. If the pages domain resolves to a local address from inside the
  Forgejo container, allow it with `FORGEJO__webhook__ALLOWED_HOST_LIST`.
- **Limits**: a site may be up to 128 MB. Override `PAGES_LIMITS_MAX_SITE_SIZE` in a
  user-config to change it; every option in the
  [upstream configuration](https://git-pages.org/running-a-server/) has a `PAGES_*` variable.
- **Admin commands** run inside the container, e.g. `git-pages -delete-site <domain>/<repo>`
  or `git-pages -analyze-storage text`.
- **Data** lives under `app-data/…/git-pages/data/`.
