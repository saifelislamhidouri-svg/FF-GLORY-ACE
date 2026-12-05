# ACE — BR Rank Glory Automation System

ACE is a rebranded, hardened web control panel and automation engine for Free Fire
BR Rank Glory (squad/clan) tracking. It ships with a coupon/credit system where the
administrator generates redeem codes that grant bot slots to users.

## Branding & Access

| Item | Value |
|------|-------|
| Brand | **ACE** |
| Telegram contact | [@ace_vvxx](https://t.me/ace_vvxx) |
| Admin code / password | `ace33321` |
| Bot nickname prefix | `ACE` |
| Squad/account file prefix | `ACE_*.json` |

## Code / Credit System

- **1 squad = 4 bots**
- Admin generates a code for **1 squad (4 bots)** or **3 squads (12 bots)**.
- Codes look like `ACE-XXXXXXXX`.
- Users redeem a code in the dashboard to receive credits; each credit = one bot slot.

Admin flow: `/admin-panel` → enter admin code `ace33321` → *Coupon Generator* →
choose **Squad Package** (1 or 3 squads) and **Quantity** (1–20) → Generate.

## Local Run

```bash
pip install -r requirements.txt
python app.py            # serves on http://0.0.0.0:20000
```

Then open `http://localhost:20000/`.

## Deploy to Vercel

The project is pre-wired for Vercel serverless:

- `api/index.py` — ASGI entrypoint that bridges ASGI ↔ the aiohttp app.
- `vercel.json` — builds `api/index.py` with `@vercel/python` and bundles
  `templates/`, `assets/`, and all Python modules via `includeFiles`.
- `requirements.txt` — pinned dependencies (protobuf 7.35.1).

### Steps

```bash
npm i -g vercel      # or use npx vercel
vercel login
vercel               # deploy a preview
vercel --prod        # deploy to production
```

Or import the repository at <https://vercel.com/new>.

### Environment variables (optional)

| Variable | Default | Purpose |
|----------|---------|---------|
| `ADMIN_PASSWORD` | `ace33321` | Admin panel code |
| `ACE_DATA_DIR` | `/tmp/ace_data` on Vercel | Writable data directory |

> **Note on serverless:** Vercel's filesystem is ephemeral/read-only except `/tmp`.
> ACE automatically stores users, coupons, squads, and history in `ACE_DATA_DIR`
> (defaults to `/tmp/ace_data`). Because `/tmp` is per-instance and not shared,
> long-running bot workers and persistent data are best hosted on a persistent
> server (VPS / Docker). The web UI, auth, coupon generation, and redemption all
> work on Vercel.

## Project Layout

```
app.py                 # aiohttp app + automation core + all routes
br_engine.py           # encrypted engine (do not edit — integrity checked)
guest_generator.py     # guest account generation
ACEFF_pb2.py           # protobuf messages (StartMatch)
ACETeam_pb2.py         # protobuf messages (team/clan)
JXE_X.py / JXE_XT.py   # compatibility aliases required by br_engine
templates/             # login, dashboard, admin, index (HTML)
assets/                # guild emblem and static assets
api/index.py           # Vercel ASGI entrypoint
vercel.json            # Vercel build/routes config
requirements.txt       # Python dependencies
```

## Security Notes

- Admin password is read from `ADMIN_PASSWORD` (default `ace33321`).
- User passwords are stored as SHA-256 hashes.
- Sessions use signed cookies.
- `br_engine.py` performs an integrity check at import time; editing its bytes will
  break the engine. Keep the `JXE_X.py` / `JXE_XT.py` alias modules in place.
