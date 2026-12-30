# TODO / open questions

Working list of things to verify or fix. Each entry records what was measured, on
which host, and what is still unknown — so it can be picked up without redoing the
investigation.

---

## Cloudflare-protected indexers blocked (Prowlarr + FlareSolverr/Byparr + Mullvad)

**Raised:** 2026-12-30
**Host:** catafalco
**Status:** closed 2026-12-30 15:25 UTC — Byparr deployed with `PROXY_SERVER=http://gluetun:8888`; 1337x test green through Mullvad (no CloudFlare warnings in Prowlarr after 13:50:17; `docker inspect` confirmed the env; `docker logs byparr` showed Challenge solved / 200 OK). RuTracker (tagged `flaresolverr`) test green at 15:24: trace shows Byparr solving both `tracker.php` and the login POST, `Authentication succeeded`, tracker page 200. FlareSolverr removed from the role; Byparr is the only solver. BitSearch is not a solver problem: Cloudflare returns HTTP 522 (origin down) for `bitsearch.to` / `solidtorrents.eu`.
**Related:** `roles/prowlarr` (`prowlarr_byparr_proxy_server`, Byparr-only), Prowlarr's built-in FlareSolverr indexer proxy (UI)

### Diagnosis

1337x (plus EZTV, BitSearch, RuTracker) showed the red test-failure triangle in Prowlarr.
Two distinct failures, same underlying cause — Cloudflare's challenge to the Mullvad exit:

| Path | Log evidence |
|---|---|
| Tagged `flaresolverr` | FlareSolverr: `Challenge detected. Title found: Just a moment...` → `Error solving the challenge. Timeout after 60.0 seconds` (500) every run since 2026-12-26; Prowlarr: `HTTP request failed: [500:InternalServerError] [POST] at [http://flaresolverr:8191/v1]` |
| No tag (direct) | Prowlarr: `Unable to access 1337x.to, blocked by CloudFlare Protection.` — direct HTTP can never pass a JS challenge |

FlareSolverr 3.5.2 works: `https://prowlarr.servarr.com/v1/ping` solves in ~0.8 s, and a
manual `request.get` for `https://1337x.to/cat/Movies/1/` **without** the `proxy` field
returned `{"status": "ok", "message": "Challenge solved!"}` with the Movies HTML (200).

Where the proxy comes from: Prowlarr `Settings → General → Proxy` (`Use Proxy`, HTTP(S)
`gluetun:8888`, `Ignored Addresses: flaresolverr`) injects
`"proxy": {"url": "http://gluetun:8888"}` into the FlareSolverr `/v1` request body, so
FlareSolverr's browser exits through Mullvad. `Ignored Addresses: flaresolverr` only
bypasses the proxy for Prowlarr's call to the solver API, not for the target fetch.

### Prepared fix (Byparr deployed 2026-12-30, verification blocked on proxy mismatch)

`roles/prowlarr` now deploys Byparr only (FlareSolverr support removed; the role deletes
any leftover `flaresolverr` container):

- `byparr` = `ghcr.io/thephaseless/byparr:latest`, same `/v1` API on 8191, Camoufox
  engine, with the network alias `flaresolverr` so Prowlarr's existing indexer-proxy host
  keeps resolving.
- Prowlarr application-side references are minimal: the built-in indexer-proxy **type** is
  still named FlareSolverr (that is the API it speaks), the indexer `flaresolverr` **tag**
  is just a label selecting the proxy, and the "requires FlareSolverr" info text in
  indexer definitions is code-level. Only optional cosmetic change: Settings → Indexer
  Proxies → FlareSolverr → rename to Byparr / Host `http://byparr:8191/` (drop the alias
  then, or keep it).
- Remember to keep the `flaresolverr` **tag** on 1337x (it selects the proxy; without it
  Prowlarr goes direct and is blocked). Tagged indexers only sync to apps carrying the
  same tag.

### Measured 2026-12-30 13:27–13:50 UTC (Byparr works; Prowlarr's follow-up fails)

Byparr solved the challenge on every Prowlarr test (`Done https://1337x.to/cat/Movies/1/
 in 15–28 s`, POST /v1 200 OK) but Prowlarr still ended with `Unable to access 1337x.to,
blocked by CloudFlare Protection.` Cause: Prowlarr's `FlareSolverr.PostResponse`
(`src/NzbDrone.Core/IndexerProxies/FlareSolverr/FlareSolverr.cs`) does NOT use the
solution HTML. It takes the returned cookies (`cf_clearance`) and UA, then **repeats the
indexer request itself** through Prowlarr's global proxy (`gluetun:8888`). Byparr ignores
the FlareSolverr JSON `proxy` field (`src/models.py` has no `proxy` attribute; pydantic
drops unknown keys), so its browser exited via the host IP: the cookie was minted for the
home IP and then presented from Mullvad → Cloudflare rejects it. (The earlier manual
`proxy`-field test therefore also ran from the host IP and did not prove VPN solving.)

Byparr supports egress proxying only via `PROXY_SERVER` env (or `X-Proxy-Server` header);
role now sets `PROXY_SERVER: http://gluetun:8888` (`prowlarr_byparr_proxy_server`) so the
solver and Prowlarr's follow-up request share the same exit IP.

### Resolution / follow-up

1. Done: `ansible-playbook catafalco.yml -K --tags prowlarr` recreated Byparr with
   `PROXY_SERVER=http://gluetun:8888`; 1337x Test reported green. Both the solver fetch and
   Prowlarr's cookie follow-up now exit via the same Mullvad address, so `cf_clearance`
   matches.
2. RuTracker: tag `flaresolverr` added and verified green (trace 15:24: Byparr solved
   `tracker.php` + `login.php` POST, replay got 302 -> `index.php` 200 -> `Authentication
   succeeded`). It is a native C# indexer (semi-private, login) — upstream issue #2801
   about login form `login=Login` vs `Вход` did not block it once the replay cookie matched
   the solver exit IP; an earlier `RuTracker Auth Failed` was from a test before/with wrong
   saved password.
3. EZTV still to confirm with a Test (definition has `info_flaresolverr`, keep tag
   `flaresolverr`); BitSearch stays untagged — site returns CF 522, retry later. Tagged
   indexers only sync to apps carrying the same `flaresolverr` tag.
4. If the Mullvad exit later changes or Cloudflare tightens again and Byparr cannot solve,
   fall back to a residential/ISP proxy in both Prowlarr's global Proxy and
   `prowlarr_byparr_proxy_server`, or accept direct egress (unset Prowlarr global proxy and
   `prowlarr_byparr_proxy_server: ""`) — direct Byparr is known to solve.
5. Sonarr's Torznab Test right after the fix returned `429 TooManyRequests` from Prowlarr:
   `GET /api/v1/indexerStatus` showed RuTracker disabled till 02:40Z due to failure backoff
   (escalation periods 1m..24h). A successful Prowlarr Test clears `DisabledTill` via
   `RecordSuccess`; the 429 then disappeared. BitSearch (id 4) stays backed off until
   2026-12-31T14:11Z from the 522s — disable it or wait for the site.
6. Separate open issue from the same logs: LimeTorrents sync to Radarr/Lidarr fails with
   `Query successful, but no results in the configured categories` (HTTP 400).

---

## InfluxDB store growth vs. 90-day retention

**Raised:** 2026-10-25
**Host:** catafalco
**Status:** closed 2026-12-22 — file-count check done; compaction does not
happen in InfluxDB 3 Core, and the owner accepts the resulting ~12-day range
cap for now (no config change; see below)
**Related:** `docs/storage-review.md` P0-4 (the daily backup copies the whole store)

### Question

`/srv/influxdb/db` was already ~450 MB after a couple of days of InfluxDB running.
Is the 90-day projection simply `450 MB × 45 ≈ 20 GB`?

### Answer: no — steady state is ~8–9 GB, not ~20 GB

`system.parquet_files` on 2026-10-25 (store covers 2026-10-21 22:30 UTC →
2026-10-25 14:01 UTC, **3.65 days**):

| Component | Size |
|---|---|
| Parquet (durable data) | 323 MB, 8.46 M rows |
| WAL + catalog + snapshots + db-indices | ~127 MB (recycled, not linear) |
| Total `/srv/influxdb/db` | ~450 MB |

Measured rates:

- **88.6 MB/day** of parquet
- **2.32 M rows/day**
- **~3 480 parquet files/day**

Projection: `88.6 MB × 90 ≈ 8.0 GB` of parquet plus ~0.1–0.2 GB of roughly constant
overhead → **~8–9 GB steady state**. It does not keep growing past that, because
`influxdb_retention_period: 90d` drops expired data (and its files). The `450 × 45`
figure is wrong twice: it assumes 225 MB/day instead of 88.6 MB/day of durable data,
and it counts the WAL as if it accumulated instead of being compacted away.

### Where the space goes

The six `docker_container_*` tables are **233 MB / 7.5 M rows**, i.e. ~72 % of the
space and ~89 % of the rows. Levers, if the store ever needs to shrink:

- `[[inputs.docker]] interval` 10 s → 60 s: cuts ~62 % of all rows (~3 GB at 90 days).
- shorter `influxdb_retention_period`.

### Open item: parquet file count vs. the query file-scan limit

12 699 parquet files in 3.65 days extrapolates to **~313 k files at 90 days**
(~165 files/table/day, ~one flush every 9 min). Day 22/23/24 all hold ~3 480 files,
so within this window nothing merged the older files. The role sets
`INFLUXDB3_QUERY_FILE_LIMIT: "2000"` (`roles/influxdb/tasks/main.yml`), which is
roughly **~12 days of a single measurement** — long-range panels (30 days) are at
risk of HTTP 500 "file scan limit", while 30-minute dashboard ranges are fine.

To check later:

1. Re-query the per-day file counts after a week or two: if older days shrink, the
   compactor is merging and the limit is not a practical problem.
2. If they do not shrink, either raise `INFLUXDB3_QUERY_FILE_LIMIT`, reduce the
   docker input frequency, or accept that long-range queries need tighter time
   ranges.

**Checked 2026-12-22 (catafalco):** neither day shrinks nor compactor exists.
`system.parquet_files` now holds **103 410 files / 2.64 GB / 69.0 M rows** across
30 days (2026-11-22 → 2026-12-22; data older than 30 days has been dropped, so
the 30d retention is active). Every full day is still **~3 450–3 530 files and
~88–90 MB** (~166 files/table/day), identical to the 2026-10-25 rate — nothing
merged the older files. The store size matches the 30-day projection
(~2.7 GB).

Consequence confirmed empirically: `SELECT count(*) FROM docker_container_cpu
WHERE time > now() - INTERVAL 15 DAY` fails with HTTP 500 "Query would scan
2000 Parquet files, exceeding the file limit", and the same for 30 days. A single
measurement is ~167 files/day, so the current limit allows only ~12 days even
for one measurement; any panel wider than that returns 500. Reducing the docker
input interval shrinks bytes/rows, not the file count per table (flush cadence
is ~9 min), so it does not fix this. `INFLUXDB3_QUERY_FILE_LIMIT` is still
`"2000"` in `roles/influxdb/tasks/main.yml`; covering 30 days of one measurement
needs ~5 000, and InfluxDB 3 Core prints that compaction is only available in
Enterprise.

**Decision (2026-12-22, owner):** accept the limit for now. Keep
`INFLUXDB3_QUERY_FILE_LIMIT: "2000"` unchanged; long-range panels must stay
within roughly 12 days of a single measurement. Revisit only if a wider panel
is needed, at which point raise the limit (6 000–10 000 for 30 days) or move
the dashboard range to <= ~12 days.

Note this interacts with P0-4 in `docs/storage-review.md`: an ~8–9 GB store is also
what gets `rsync --delete`'d into `docker-volumes-backup` and mirrored to julia every
day if the backup source is not narrowed to the configuration only.

**Resolved (P0-4):** the InfluxDB service backup now passes an rsync exclude for
`/db/` (`influxdb_backup_exclude_paths`), and `generic_backup.sh` uses
`--delete-excluded` so the store copy left by previous runs is removed from
`docker-volumes-backup` on the next run. Only `admin-token.json`, `explorer/` and
`plugins/` are backed up, and the container is no longer stopped for the job.

**Retention changed:** catafalco now sets `influxdb_retention_period: "30d"` in
`host_vars/catafalco/vars.yml`. The 90-day projection above therefore no longer
applies to this host; expect roughly `88.6 MB/day × 30 ≈ 2.7 GB` of parquet at
steady state.

---

## Torrent VPN gateway (gluetun)

**Raised:** 2026-12-14
**Host:** catafalco
**Status:** cutover done 2026-12-21 (gluetun, deluge, slskd running; old store cleaned).
Verified 2026-12-21 22:10 UTC: slskd healthy/logged in on :5030, SWAG vhosts point at
`gluetun` and reloaded cleanly; killswitch verified 2026-12-21 (`docker stop gluetun`
→ `docker exec deluge wget https://am.i.mullvad.net/connected` fails with bad address).
End-to-end SWAG check (`https://deluge.<site>`, `https://slskd.<site>`) confirmed in a
browser by the owner. `/srv/deluge/data` (the old `/data` bind mount) was deleted by
the owner; it was not mounted by the current container, which binds only `/config` and
`mergerfs_root/Downloads` → `/home/nobody/Downloads`.
App-level HTTP proxy was migrated
off the old binhex privoxy (`deluge:8118`) in Sonarr/Radarr/Lidarr/Prowlarr
(done 2026-12-21); verified no new SkyHook `deluge:8118` errors after the edit.
**Related:** `roles/gluetun`, `roles/deluge`, `roles/slskd`, `catafalco.yml`

### Why

binhex archived `arch-delugevpn` on 2026-11-29 (archive notice commit; last
functional change 2026-11-12). The image still runs, but it receives no
Deluge/libtorrent security rebuilds, and it bundled four things in one
container: tunnel, killswitch, torrent client and proxy. `gluetun` takes the
tunnel and killswitch; Deluge and slskd run in its network namespace. hotio was
not an option: it ships no Deluge image, and `hotio/base` is a build base, not a
gateway.

### Layout

```
arr_network (docker bridge)
├── gluetun   ← the only member that owns a tunnel; also the HTTP proxy :8888
├── swag, radarr, sonarr, prowlarr, lidarr, lazylibrarian
└── gluetun's namespace
    ├── deluge  :8112   (no network of its own)
    └── slskd   :5030   (no network of its own)
```

SWAG and the servarr containers reach a guest's UI as `gluetun:<port>`; there is
no port publishing. The servarr containers reach the proxy as `gluetun:8888`.

### Design rules

- A namespace guest has **no** network: no ports, no `networks:`, no second
  listener on a port already used inside the namespace.
- gluetun's own image `HEALTHCHECK` is the proof the tunnel and killswitch are
  up. `roles/gluetun` polls it and aborts the play otherwise, so a guest never
  starts against an unprotected namespace. Do not replace it with a sleep.
- One Mullvad WireGuard key = one device slot, shared by everything behind the
  tunnel. That is what keeps one subscription covering the stack.
- gluetun's SOCKS endpoint is Shadowsocks (AEAD), not plain SOCKS5, so slskd
  joins the namespace instead of using a proxy. gluetun's HTTP proxy has no
  privoxy-style filtering.

### What to put in the vault (only two values)

From the Mullvad WireGuard config file (any server `.json`, the values are the
same for all of them):

| WireGuard file | Ansible variable | File |
|---|---|---|
| `[Interface] PrivateKey` | `gluetun_wireguard_private_key` | `host_vars/catafalco/secret.yml` (vault) |
| `[Interface] Address` IPv4 part, `/32` kept | `gluetun_wireguard_addresses` | `host_vars/catafalco/vars.yml` |

`[Peer] Endpoint` is **not** used: gluetun asks Mullvad for its server list and
picks a server from `gluetun_server_cities` (`Milan`, `Zurich` here). Pinning the
endpoint hostname is possible but discouraged — when Mullvad retires a hostname
the container stops working until the filter changes.

### If the tunnel never becomes healthy

Measured on first deploy: gluetun looped `Connecting to <relay>:51820` → healthcheck timeout,
forever. The decisive numbers were on the WireGuard interface (named `tun0` here, not `wg0`;
the image ships no `wg` binary):

```
docker exec gluetun ip -s link      # RX 0 B / 0 packets, TX 148 B / 1 packet
docker exec gluetun cat /tmp/gluetun/ip   # empty
docker exec gluetun ping -c3 -I 10.67.84.217 1.1.1.1   # 100% loss
```

`TX 148 B` is exactly one WireGuard **handshake initiation**, with no reply. Without a
reply, nothing downstream can be the cause: not DNS, not the interface `Address` (a wrong
address still gets the key-based handshake reply), not MTU, not routing, not the chosen
relay. The cause was a **wrong / rotated private key**: Mullvad silently ignores a
handshake from a public key it does not know. Use `PrivateKey` and `Address` from the
same freshly generated `.json` (generating a config replaces that device's key), and check
the account has time left.

Other rows of the same table:

| Counters (`ip -s link`) | Meaning |
|---|---|
| TX grows, RX stays 0 | no handshake reply: unknown key, or UDP 51820 not leaving/returning |
| RX and TX both grow, `ip` file empty | tunnel carries packets; only DNS is broken |
| both ~0 | nothing is egressing at all |

`ping -I` in the Alpine image takes a **source IP**, not an interface name (that is why
`-I wg0` reports "bad address" rather than "no such device"). For a real handshake readout,
enter the namespace from the host: `sudo nsenter -t $(docker inspect -f '{{.State.Pid}}'
gluetun) -n wg show`.

### Cutover checks (in order)

1. [x] **Done 2026-12-21** — gluetun healthy; `docker exec gluetun wget -qO-
   https://am.i.mullvad.net/connected` → `You are connected to Mullvad (server
   it-mil-wg-003)`, IP 178.249.211.101.
2. [x] **Done 2026-12-21** — Deluge started from the existing store and loaded
   all 36 torrents; slskd healthy and answers on `127.0.0.1:5030` inside the
   gateway namespace.
3. [x] **Confirmed** — Deluge logs `on_alert_external_ip: 178.249.211.101`
   (Mullvad Milan). The fake-torrent tracker check is optional.
4. [x] **Done** — egress inside guests is the Mullvad IP (Deluge log above,
   `docker exec gluetun sh -c 'wget -qO- https://am.i.mullvad.net/connected'`).
5. [x] **Done 2026-12-21** — killswitch: `docker stop gluetun`, then
   `docker exec deluge wget -T3 -qO- https://am.i.mullvad.net/connected` failed
   with `wget: bad address 'am.i.mullvad.net'` (no route out of the shared dead
   namespace); `docker start gluetun` restored the gateway, then guests restart
   (`docker restart deluge slskd`) so they rejoin the new namespace.
6. [x] **Done** — SWAG: `https://deluge.<site>` and `https://slskd.<site>`
   load (vhosts point at `gluetun`). Verified 2026-12-21: both deployed vhost
   files use `set $upstream_app gluetun;` (:8112 / :5030) and SWAG reloaded
   nginx cleanly after each change. End-to-end browser check confirmed by the
   owner; the sandbox had no DNS for `<site>`.
7. [x] **Done 2026-12-21** — manual app edits: Sonarr/Radarr/Lidarr/LazyLibrarian
   download-client host `deluge` → `gluetun` (port 8112), credentials/labels
   unchanged. Verified: LazyLibrarian `config.ini` now has
   `deluge_host = gluetun` and logs `Deluge: Connection successful`; the last
   `Name does not resolve (deluge:8112)` entries in Sonarr/Radarr/Lidarr were
   at 22:21/22:13/22:22 UTC and no new ones appeared after the edits (RSS syncs
   at 22:26 clean). No slskd/Soulseek download client was present in Lidarr
   (Soularr is not deployed), so no 5030 host edit was needed there.
8. [x] **Done** — torrents resumed with labels and save paths unchanged.

### Post-cutover cleanup (catafalco, done by hand 2026-12-21)

Verified on the host after the cutover: the running container is LinuxServer
(`/lsiopy` in its logs, `[ls.io-init] done`), gluetun has been healthy 6 days,
Deluge loaded its 36 torrents and reported `on_alert_external_ip: 178.249.211.101`
(a Mullvad Milan exit). Logs now go to `docker logs` (s6), not to files.

Removed from `/srv/deluge/config`:

- `wireguard/` — the old `wg0.conf` (a private key, no longer used by anything)
- `privoxy/` — binhex's proxy tree
- `python-eggs/` — old setuptools cache
- `supervisord.log`, `supervisord.log.[1-5]` — ~63 MB of binhex supervisor logs
- `deluged.log`, `deluge-web.log` — binhex supervisor output; the new container
  logs to `docker logs`
- empty `custom-cont-init.d/`, `custom-services.d/`

Deliberately kept: `*.bak` (Deluge's own rotating backups — `deluge/config.py`
moves the old file to `<name>.bak` on every save), `deluged.pid` (written by
Deluge), `plugin_cache/` and `archive/` (Label plugin state), `perms.txt`,
`auth`, `hostlist.conf`, `ssl/`, `icons/`.

Verified after cutover: `/srv/deluge/config` has none of the binhex leftovers;
`plugins/.python-eggs`, `plugins/`, `state/`, `label.conf`, `web.conf`,
`session.state` and the 11-byte `deluged.log` ("Exiting...") were created by
the LinuxServer container. `core.conf` parses cleanly, `download_location` is
`/home/nobody/Downloads` and `listen_interface` is the Mullvad tunnel address (`10.67.84.217`).
Two stale-but-dormant paths remain in `core.conf`: `torrentfiles_location:
/data/torrents` (`copy_torrent_file` is false) and `move_completed_path:
/data/completed` (`move_completed` is false) — harmless, but worth resetting if
either feature is ever enabled.

`/srv/deluge/data` (the old `/data` bind mount) was deleted by the owner after the
cutover; it was never mounted by the current container.

### Known landmines

- **`exposed_ports` cannot be combined with `network_mode: "container:…"`.**
  Docker rejects the create with `conflicting options: port exposing and the
  container type network mode`. Namespace guests declare no ports at all; SWAG
  reaches them on the gateway (`gluetun:<port>`).
- LinuxServer runs `deluged -c /config` and creates `/config/core.conf` +
  `/config/torrents` when missing. That is why the role mounts the directory
  holding `core.conf` at `/config`: a wrong mount does not error, it starts an
  empty session.
- **Deluge's `core.conf` is two concatenated JSON objects**, a
  `{"file": 1, "format": 1}` header followed by the settings. `from_json`
  rejects it (`Extra data`); the role strips the header before parsing the two
  values it asserts. Never rewrite the file with `to_json`; keep Deluge's own
  format.
- The binhex image had set `outgoing_interface: "wg0"` in `core.conf` and the
  client was listening on the tunnel IP. The gateway's interface is named
  differently (`tun0` under gluetun v3.41.3) and the killswitch already
  enforces the route inside the shared namespace. The current store has
  `outgoing_interface: ""`; the role no longer edits `core.conf`, but still
  asserts `listen_interface` is the tunnel address (binding to all interfaces
  would expose libtorrent on the bridge) and that `download_location` matches
  the mergerFS mount (`/home/nobody/Downloads`).
- The Deluge role no longer discovers the store path or download path: it uses
  `{{ docker_dir }}/deluge/config` and `/home/nobody/Downloads` as fixed
  defaults, reads `core.conf` only to validate, and does not stop the container
  before starting it.
- binhex leftovers in `/srv/deluge/config` (`wireguard/`, `privoxy/`,
  `openvpn/`, logs) are outside the tunnel now; delete them after a successful
  cutover. Keep `/srv/deluge/data` until you are sure no torrent points there.
- `--tags deluge` or `--tags slskd` alone fails when the gateway is missing (by
  design); the gluetun role carries the `containers`/`servarr` tags, so a normal
  `--tags containers` run keeps the order.
- Stopping or recreating gluetun destroys its network namespace; the guests keep
  running in the dead namespace (they do not auto-restart, `unless-stopped` only
  acts on Docker daemon start). After gluetun is back they still have no
  network until restarted: `docker restart deluge slskd`. Their vhosts 502
  meanwhile — not a leak.
- The server catalogue is **embedded in the image** (`//go:embed servers.json`) and
  the updater's first refresh runs only after `UPDATER_PERIOD` (24 h default), so a
  freshly pinned tag can still pick relays retired since its build date, burning a
  few 6-second retries before landing on a live one. That is harmless but noisy;
  bumping the pin refreshes the catalogue.
- The gateway proxy has no auth by default; set
  `gluetun_http_proxy_user`/`gluetun_http_proxy_password` if anything beyond
  the Docker network can reach `:8888`.
- **App-level HTTP proxy pointed at `deluge:8118`** (the binhex privoxy that no
  longer exists), causing `[Warn] SkyHookProxy: Name does not resolve
  (deluge:8118)` during metadata lookups in Sonarr/Radarr. Fixed 2026-12-21 in
  Sonarr/Radarr/Lidarr/Prowlarr; check any future app for a leftover privoxy
  proxy setting on `8118`.

### Deliberately not done

- The servarr containers do **not** egress through the tunnel. Their traffic is
  API/UI/metadata, not swarm traffic, and proxying them needs a correct
  `NO_PROXY` for every internal call (Sonarr <-> Prowlarr <-> Deluge), or their
  sync breaks while looking healthy. Prowlarr's indexer traffic is the only
  privacy-relevant part; that is a follow-up to verify, not to guess.
- Mullvad does not port-forward, so the client is not connectable: fewer inbound
  peers, worse seeding, and some private trackers may mark it unconnectable. No
  repo change fixes this; only a provider change would.

### Rollback

There is no switch: `git revert` the change. The archived binhex image is still
pullable, but reverting restores the old shape, not upstream maintenance.

---

## SMART dashboard missing idle mechanical disks after Data2 replacement

**Raised:** 2026-12-22
**Host:** catafalco
**Status:** open — dashboard query fixed in the repo; needs a deploy

**Symptoms:** the S.M.A.R.T. dashboard listed six serials but only showed one
mechanical drive (Data1). `smart_device` rows for `Data2` still carried the old
serial `ZVTFE2SL` (removed in the 2026-11-22 replacement) and no rows existed for
`ZVTG3QK6`. Journal showed Telegraf still calling smartctl on
`ata-ST18000NT001-3NF101_ZVTFE2SL` every 5 minutes: `--tags telegraf,smartd` had
not been run after the `host_vars` serial change (the runbook step).

**Second cause:** "Detected Disks" queried `smart_attribute`, which has no rows
for a disk in standby (`nocheck = "standby"`), so even correctly polled idle
mechanical disks disappeared from the table. The panel now queries
`smart_device` (every poll, including standby) and falls back to the host_vars
model via `CASE`, so all monitored disks are listed. Temperature/history panels
still have no series for a disk that stayed in standby for the whole window —
that is the intentional `spanNulls: false` behaviour, not missing data.

**To finish:** `ansible-playbook catafalco.yml -K --tags "telegraf,smartd,grafana"`
and restart Grafana (provisioning reload). Verify `ZVTG3QK6` replaces `ZVTFE2SL`
in `smart_device` and the Detected Disks panel lists Data1, Data2, Parity1.

---

## Grafana admin password not vault-sourced (B-03)

**Raised:** 2026-12-22
**Host:** catafalco
**Status:** closed 2026-12-22 — standard rsync backup job added for the data directory
**Related:** `docs/backup/backup-plan.md` B-03 / B-P1-4

**Issue:** Grafana was to be treated as rebuildable (single admin user) on the
condition that the password comes from the vault. The role does not set
`GF_SECURITY_ADMIN_PASSWORD` and no `grafana_admin_password`-style variable
exists, so the password hash lives only in `/srv/grafana/data/grafana.db`.
There was no Grafana backup job either.

**Resolution:** `roles/grafana` now includes the standard `backup_service.yml`
job: daily at 05:00, stops `grafana`, rsyncs `/srv/grafana` to
`docker-volumes-backup` with `/provisioning/` excluded, so only the bind-mounted
`/srv/grafana/data` is backed up. The existing rclone job carries it to julia.
No vault-source wiring added; no backup job is needed for SWAG (rebuildable from
Ansible + vault) or Stirling PDF (disposable).
