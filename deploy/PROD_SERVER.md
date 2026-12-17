# The production server: how it is set up and how to run it

Written for: anyone with sudo on the AI/ML box who has to update, restart, fix or hand over the
**production** moderation service.

**Live at:** `https://boncaiprodapi.boncnetwork.com` (Swagger at `/docs`). This is
**production**: the main .NET backend's calls and real member content belong here. Testing
belongs on staging (`https://boncaistageapi.boncnetwork.com`, see
[STAGING_SERVER.md](STAGING_SERVER.md)).

Production is a **second, separate copy of the service on the same machine as staging**,
cloned from staging on 2026-12-17. It has its own user, checkout, virtualenv, databases, port,
systemd unit and backups. The two share nothing at run time: restarting or breaking one does not
touch the other. The commands here differ from staging's only in their names, and **the
difference matters**. A command copied from the staging runbook without changing
`moderation` to `moderation-prod` acts on staging.

---

## Where everything is

| What | Production | (Staging, for comparison) |
|---|---|---|
| Host | Contabo VPS `vmi3798389`, 77.216.146.113, Ubuntu 24.04, 8 cores, 23 GB. **Shared** with other services. | same machine |
| Code | `/opt/moderation-prod` (a git checkout), owned by **`moderation-prod`** | `/opt/moderation`, `moderation` |
| Python | `/opt/moderation-prod/.venv` | `/opt/moderation/.venv` |
| Settings and secrets | `/opt/moderation-prod/flask_api/.env`, `chmod 600`, owner `moderation-prod` | `/opt/moderation/flask_api/.env` |
| Service | systemd unit **`moderation-prod-api`** | `moderation-api` |
| App server | gunicorn on **127.0.0.1:8006**, reachable only through nginx | 127.0.0.1:8005 |
| Public entry | the **shared** nginx site `bonc-legal-prod` plus our snippet; see [nginx](#nginx-the-domain-is-shared) | its own site `boncaistageapi` |
| Certificate | Let's Encrypt, on the shared site, renews itself | its own |
| Data | `flask_api/data/admin.db` (moderation levels, audit log, blocklist), `system.db` (image database), `uploads/` | same layout |
| Image dataset | `/opt/moderation-prod/images` (copied from staging) | `/opt/moderation/images` |
| Backups | `/var/backups/moderation-prod`, daily at 04:00, last 14 kept | `/var/backups/moderation`, 03:30 |

Other services on this machine are not ours: `bonc-legal`, `bonc-bite`, the sites `aiapi.`
and `aistageapi.boncnetwork.com`, and whatever listens on ports 8002, 8003 and 8090. The SVM Astra
AI app under `/svm/` on our domain belongs to the `bonc-legal-prod` deployment; it shares the
domain with us (see below).

### What production started with

Cloned from staging on 2026-12-17:

- **Copied:** the code (`main` at 7bc1b64), all models including the admin-retrained image
  probe and `visual_policy.yaml`, the image database (`system.db`) and dataset, admin uploads,
  and the admin moderation settings (levels and on/off per surface).
- **Not copied:** staging's moderation log and blocklist. Production started with both empty.
- **`.env`**: staging's, with the port, the CORS origins and any `ADMIN_TOKEN`/`SECRET_KEY`
  changed (see [Settings](#settings-in-env-that-differ-from-staging)).

> **Check which surfaces are moderated.** The settings copied from staging had moderation
> switched **off** for 10 of 12 surfaces (only `job` and `network_article` were checked). Every
> other submission is published with "Published without being checked". Whatever the
> current state is, `/ready` lists it:
>
> ```bash
> curl -s https://boncaiprodapi.boncnetwork.com/ready | python3 -c "import sys,json;print(json.load(sys.stdin)['Data']['moderation_disabled_for'])"
> ```
>
> `[]` means every surface is moderated. An admin changes this from the admin panel or with
> `PUT /v1/admin/moderation-settings`.

---

## Everyday commands

```bash
systemctl status moderation-prod-api                       # running? since when?
sudo journalctl -u moderation-prod-api -n 100 --no-pager   # recent log (sudo, or it shows nothing)
sudo journalctl -u moderation-prod-api -f                  # follow it live
sudo systemctl restart moderation-prod-api                 # ~20-60 s while the models load
curl -s http://127.0.0.1:8006/ready; echo                  # "status":"ready" once loaded
sudo -u moderation-prod /opt/moderation-prod/.venv/bin/python /opt/moderation-prod/flask_api/scripts/check_deploy.py --url http://127.0.0.1:8006
```

`check_deploy.py` is the check that matters. `/ready` says "ready" even when the image model or
the Hindi OCR model is missing and every picture goes through unexamined. It also runs before
every start (`ExecStartPre`), so a missing model stops the service from starting.

**A restart interrupts production moderation for up to a minute.** Tell the .NET team first,
and avoid busy hours.

---

## Updating to a new version

**Update staging first**, check it, then production. Both run the same code, so staging is where a
bad release should show up.

```bash
cd /opt/moderation-prod
sudo -u moderation-prod git status --short        # READ THIS FIRST - see below
sudo -u moderation-prod /usr/bin/python3 deploy/backup.py --app-dir /opt/moderation-prod --dest /var/backups/moderation-prod --keep 14
sudo -u moderation-prod git stash push -m pre-update   # "No local changes to save"? then skip the pop below
sudo -u moderation-prod git pull
sudo -u moderation-prod git stash pop
sudo -u moderation-prod git lfs pull              # the text model is in LFS
sudo -u moderation-prod .venv/bin/pip install -r flask_api/requirements.txt
sudo systemctl restart moderation-prod-api
sudo -u moderation-prod .venv/bin/python flask_api/scripts/check_deploy.py --url http://127.0.0.1:8006
```

Run git as `moderation-prod`. As your own user, git refuses with "dubious ownership"; don't
silence that with `safe.directory`.

**Admins change tracked files from the dashboard.** The policy screens rewrite
`flask_api/config/visual_policy.yaml`, and retraining rewrites `models/img_v1/probe.npz`,
`prompts.npz` and `model_meta.json`. If `git status` lists them, that is admin work on
production. **Never `git checkout` or `git reset` it away.** The stash/pull/pop above keeps it;
on a conflict, keep the admin's version.

A change only to `docs/openapi.yaml` (the Swagger spec) needs no restart: the file is read on
every request.

**Python packages.** `pip install -r requirements.txt` takes the newest versions the file
allows, which can differ from staging's. The first install of production pulled a release that
stopped the text model loading (`AttributeError` on `tokenizers.Tokenizer`). If an update
does that, make production's packages identical to staging's:

```bash
sudo -u moderation /opt/moderation/.venv/bin/pip freeze > /tmp/staging-freeze.txt
sudo -u moderation-prod /opt/moderation-prod/.venv/bin/pip install --no-cache-dir -r /tmp/staging-freeze.txt
sudo systemctl restart moderation-prod-api
```

Run `scripts/fetch_modra_image.py` or `scripts/fetch_ocr_langs.py devanagari` only if
`check_deploy.py` says a model is missing. If the admin policy APIs answer
`500 encode_failed` ("missing …/text_model.onnx"), fetch the text encoder once:

```bash
cd /opt/moderation-prod/flask_api
sudo -u moderation-prod /opt/moderation-prod/.venv/bin/python scripts/fetch_modra_image.py --with-text-encoder
sudo -u moderation-prod /opt/moderation-prod/.venv/bin/python scripts/fetch_modra_image.py --verify
```

**Never run `deploy/install.sh` on this machine.** It is written for `/opt/bonc`, user `bonc`,
unit `bonc-api` and port 8000.

---

## Settings in `.env` that differ from staging

Everything not listed here is the same as staging; see the table in
[STAGING_SERVER.md](STAGING_SERVER.md#settings-in-env-that-matter-here). Read a value with
`sudo grep '^NAME=' /opt/moderation-prod/flask_api/.env`. Restart after any change.

| Key | Production | Why |
|---|---|---|
| `GUNICORN_BIND` | `127.0.0.1:8006` | 8005 is staging |
| `ADMIN_CORS_ORIGINS` | `https://admin.boncnetwork.com` | the production admin frontend only. Staging also allows `stageadmin.` and `localhost:5173`; production does not. |
| `SERVICE_TOKEN` | **empty** | `/v1/moderate*` is **open to anyone**, as on staging, by choice at deploy time. To require a token, see below. |
| `AUTH_DISABLED` | `0` | admin APIs need a BONC admin sign-in (`/ready` shows `admin_auth: enforced`) |
| `ADMIN_TOKEN`, `SECRET_KEY` | new random values if staging had any | never share a secret between the two |

To require a token from the .NET backend, generate it on the server (it is never printed):

```bash
sudo sed -i "s/^SERVICE_TOKEN=.*/SERVICE_TOKEN=$(openssl rand -hex 32)/" /opt/moderation-prod/flask_api/.env
sudo systemctl restart moderation-prod-api
curl -s https://boncaiprodapi.boncnetwork.com/ready | grep -o '"service_auth":"[a-z]*"'   # "enforced"
```

The .NET backend must then send `Authorization: Bearer <token>`, and calls without it get 401.
Agree the switch-over time with them, and hand the value over privately.

---

## nginx: the domain is shared

`boncaiprodapi.boncnetwork.com` is **not** a site of ours. It is served by
`/etc/nginx/sites-available/bonc-legal-prod`, which belongs to the `bonc-legal-prod` deployment
and holds the domain's only server block and its certificate (Certbot-managed). That block:

1. includes `snippets/bonc-legal-prod.conf`, which sends **`/svm/`** to SVM Astra AI;
2. includes **`snippets/moderation-prod.conf`**, which is ours (added 2026-12-17, line 9 of
   the site file);
3. answers **404** for every other path.

Our snippet sends exactly five paths to `127.0.0.1:8006`, with `client_max_body_size 20m`
(uploads are capped at 15 MB by the app) and 180 s proxy timeouts:

```nginx
location ~ ^/(v1/|ready$|health$|docs$|openapi\.yaml$) { proxy_pass http://127.0.0.1:8006; ... }
```

**Rules for this setup:**

- **Edit only `/etc/nginx/snippets/moderation-prod.conf`.** If the app gets a new top-level path,
  add it to the regex there. Check it does not clash with `/svm/`.
- **Never create a separate nginx site or server block for `boncaiprodapi`.** nginx then reports
  `conflicting server name … ignored` and keeps only one of them.
- **Never run `certbot` for this domain.** The certificate belongs to the shared site and renews
  itself.
- Before touching the shared site file itself, tell whoever owns `bonc-legal-prod`. A copy
  from before our include was added is in `~rudra/bonc-legal-prod.nginx.bak-*`.

```bash
sudo nginx -t && sudo systemctl reload nginx       # after any edit; a failed -t changes nothing
sudo grep -n 'include snippets' /etc/nginx/sites-available/bonc-legal-prod   # both includes present?
sudo certbot certificates 2>/dev/null | grep -A4 boncaiprodapi              # expiry date
sudo tail -50 /var/log/nginx/error.log
```

After any nginx change, check both apps from outside:

```bash
for p in ready docs v1/admin/policy/labels svm/; do curl -s -o /dev/null -w "/$p %{http_code}\n" https://boncaiprodapi.boncnetwork.com/$p; done
# expect: /ready 200, /docs 200, /v1/admin/policy/labels 401, /svm/ 200
```

---

## Memory

The unit was made from staging's, so it has the same limits. Check them with:

```bash
systemctl show moderation-prod-api -p MemoryCurrent -p MemoryPeak -p MemoryHigh -p MemoryMax
cat /sys/fs/cgroup/system.slice/moderation-prod-api.service/memory.events   # "high" climbing = throttled
free -h
```

One worker with both models is ~1.45 GB before its first picture and ~1.75–1.9 GB at a normal
peak (OCR loads on the first image and is never released). Staging runs the same again beside
it. If images get slow or answer 504, read the memory section of
[STAGING_SERVER.md](STAGING_SERVER.md#memory-the-limits-and-what-happens-when-they-are-wrong):
the cause and the checks are the same.

---

## Backups

`moderation-prod-backup.timer` runs `deploy/backup.py` daily at 04:00 (staging's runs at 03:30),
as `moderation-prod`, into `/var/backups/moderation-prod`, keeping 14. It covers both databases
(copied with SQLite's online backup and integrity-checked), admin uploads, the admin-edited
config and the probe files. It does **not** cover `.env` or the `images/` dataset.

```bash
systemctl list-timers moderation-prod-backup.timer                  # next run
sudo systemctl start moderation-prod-backup                         # one now
sudo journalctl -u moderation-prod-backup -n 5 --no-pager           # "wrote ... .tar.gz"
```

**Restore:**

```bash
sudo systemctl stop moderation-prod-api
cd /tmp && sudo -u moderation-prod tar -xzf /var/backups/moderation-prod/moderation-YYYYMMDD-HHMMSS.tar.gz
sudo -u moderation-prod cp -a /tmp/flask_api/. /opt/moderation-prod/flask_api/
sudo systemctl start moderation-prod-api
```

The backups sit on the same disk as the service: they protect against a bad admin edit or a
corrupted database, not against losing the server. Copy the newest archive off the box now and
then.

---

## When something is wrong

Most symptoms and causes are the same as staging's
([table](STAGING_SERVER.md#when-something-is-wrong)); use the `moderation-prod` names. These
are specific to production:

| Symptom | Likely cause | Look at |
|---|---|---|
| nginx 404 on `/ready` or `/v1/...` | our `include` line is missing from the shared site, or the snippet was removed | `sudo grep -n 'include snippets' /etc/nginx/sites-available/bonc-legal-prod` |
| `/svm/` broken after an nginx change | an edit to the shared site, not to our snippet | restore the site file and `nginx -t` |
| `502 Bad Gateway` on our paths | `moderation-prod-api` is down or still loading | `systemctl status moderation-prod-api`, journal |
| `/ready` shows a `model_error` with `AttributeError` | Python packages drifted from staging's | the `pip freeze` fix under [Updating](#updating-to-a-new-version) |
| Submissions return "Published without being checked" | moderation switched off for that surface in the admin settings | `moderation_disabled_for` in `/ready` |
| The .NET backend times out, nothing in the nginx log from its address | the call never arrives: its outbound firewall, or a wrong URL | `sudo zgrep -h '<its IP>' /var/log/nginx/access.log*` |
| A change "did nothing" | it was made on staging (`/opt/moderation`, `moderation-api`) | the names in the first table |
