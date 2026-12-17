# Moisei Restaurant — agent brief (read first)

Static restaurant site for **moisei.uk**. Owner context: TTMMs (Ivan).

## Canonical locations

| What | Where |
|---|---|
| Local code | `~/Desktop/projects/moisei` |
| Git | `git@github.com:Vasylevsk/moisei.git` · working branch often `seo/conservative-optimisation` (check before push) |
| Live server | portfolio `root@159.65.82.96` · `/var/www/moisei` |
| Stack | Static HTML/CSS/JS + menus/assets — nginx root, no PM2 |
| Legacy deploy scripts | `deploy.sh` / `deploy-server.sh` (paths may be stale — prefer explicit rsync) |

There is **no `.git` on the live nginx root**. File deploy only.

## Deploy / safety

- Live is source of truth. Before content work: rsync live → Mac (no blind `--delete`).
- Deploy only deliberately: rsync Mac → `/var/www/moisei` after review; smoke `https://moisei.uk/`.
- Do **not** deploy `_backups/`, SEO isolates, or `node_modules`.
- Old `deploy.sh` expects `git pull` on server — live tree is file-based; do not assume git on server.

## Working rules for agents

1. Open only `~/Desktop/projects/moisei`.
2. Match existing HTML typography/menus; do not restyle casually.
3. Confirm current git branch before commit/push.
4. Chat starter: `portfolio · moisei.uk · ~/Desktop/projects/moisei · github.com/Vasylevsk/moisei`
