# ugrab

> ugreen media downloader — bulk-download every photo and video of a person from a UGREEN NAS, by face.

The UGOS Photos web UI lets you browse a person's face-recognition matches but doesn't have a "download all" button. `ugrab` calls the same API the web UI uses, paginates through every match (photos, videos, GIFs, Live Photos), and copies the originals from the NAS share into a local folder.

```
╭────────────────────────────────────────╮
│  ugrab • ugreen media downloader        │
│  https://github.com/3dprogramin/ugrab  │
╰────────────────────────────────────────╯

✓ Found saved config:
  Person UUID : 5ed31ec2-b66d-5ec3-ba22-628b0119f5ce

Use saved config (Y) or paste new curl (n)? [Y/n] 

Enter a name for this download (folder will be downloads/<name>/): alice

[+] Fetching photos for person 5ed31ec2-… (alice)...
  Offset 0: got 174 paths (total: 174)

✓ Done. 174 paths fetched.

[+] Checking for paths outside /volume1/photos...
✓ All 174 paths are inside /volume1/photos — good to go.

[+] Ready to copy photos:
  Source mount : /mnt/tmp  (i.e. /volume1/photos on the NAS)
  Destination  : ~/ugrab/downloads/alice  (flat, no subfolders)
  Photos       : 174

✓ Copy complete: 174 copied, 0 renamed
Files are in: ~/ugrab/downloads/alice
```

## Status

| Surface | Status |
| --- | --- |
| Bash CLI (this repo) | working |
| Chrome / Firefox extension | planned (see [Roadmap](#roadmap)) |

## How it works

1. Reads auth from `.env`, or asks you to paste a "Copy as cURL" if the env doesn't exist (or you opted to refresh it). The four headers + the person UUID are extracted from the paste and saved.
2. Asks for a folder name.
3. POSTs to `/ugreen/v5/photo/ai/picture/list` with the person's face-album UUID and your live session headers.
4. Pages through results with `offset` + `limit=1000` until the server stops returning new rows.
5. Writes every `file_path` to a temp `photos.txt`.
6. Sanity-checks that all paths live under `/volume1/photos` (anything else can't be reached via the standard NFS mount and gets flagged).
7. Asks you to confirm.
8. Mounts the NAS share at `/mnt/tmp` if it isn't already (read-only).
9. Copies every photo, flat, into `./downloads/<name>/` — collision-safe (suffixes `_1`, `_2`, … on filename clashes). The shared `./downloads/` container is created on demand; the per-person folder underneath is wiped fresh each run.
10. Cleans up the temp file. Writes `<name>.failed.log` next to the script if any copies failed; deletes it otherwise.

## Requirements

- `bash`, `curl`, `jq`, `mountpoint`, `sudo`
- An NFS-reachable photos volume (read-only is fine)
- A logged-in UGOS Photos web session — the script reuses your browser's auth headers

## Setup

```bash
git clone https://github.com/3dprogramin/ugrab.git
cd ugrab
```

That's it — there's no env file to fill in by hand. The script handles auth setup interactively on first run.

If your NAS's NFS export differs from `192.168.1.250:/volume1/photos` or you want a different local mount than `/mnt/tmp`, edit the `LOCAL_MOUNT` and `NFS_SOURCE` constants near the top of `ugrab`.

## Usage

```bash
./ugrab
```

No command-line arguments. The script walks you through:

1. **Auth.** First run: paste a "Copy as cURL" command from your browser's DevTools. See [How to find the right request](#how-to-find-the-right-request) below.
   Subsequent runs: it asks whether to reuse the saved config or paste a fresh curl.
2. **Name prompt.** Type a folder name; photos and videos will land in `./downloads/<name>/`.
3. **Sanity check + confirm.** Press Enter to start copying.

### How to find the right request

You need one specific request — the **picture-list** call the web UI makes when you open a person. Not just any request to `/ugreen/...`; the body of this one is what contains the person's UUID.

1. Log into the UGOS Photos web UI in your browser.
2. Open DevTools: press **F12** → click the **Network** tab.
3. Under **People** (or **Faces**), click the person whose photos & videos you want.
4. In the Network panel, find the **POST** request to `/ugreen/v5/photo/ai/picture/list`. Tip: type `picture/list` into the Network filter box to narrow it down — it's the request that fires the moment you open the person.
5. Right-click that request → **Copy** → **Copy as cURL** (`bash` form on Linux/macOS — Firefox calls it "Copy as cURL", Chrome shows it under "Copy" submenu).
6. Paste it into ugrab's prompt and hit Enter. The script auto-detects when it's complete and moves on.

To download a *different* person, paste a fresh curl: open the new person in the Photos UI first, then re-copy a `picture/list` request from the Network panel.

Tokens expire on logout / after some idle time — paste a fresh curl whenever the script reports auth errors.

## Output

- Photos land in `./downloads/<name>/`, flat (directory structure on the NAS is discarded).
- Collisions get `_1`, `_2`, … suffixes appended before the extension.
- The summary line at the end calls out non-zero `failed` and `skipped` counts in red / yellow on their own lines so they're hard to miss.
- On any `cp` failure, the actual error is appended to `<name>.failed.log` with the source path. Clean runs delete this log automatically.

## Roadmap

- **Browser extension** (Chrome / Firefox) — same backend logic, but invoked from inside the UGOS Photos UI itself: right-click a person and "Download all". The extension would call the API directly (no NFS mount needed for that path) and stream files to the browser's downloads folder.
- **Per-album download** (not just per-person)
- **Date-range filtering** via the `advanced_option` knobs the API already accepts

## Notes

- The UGOS API endpoints change with firmware updates. This implementation targets `v5/photo/ai/picture/list` (April 2026). If a future firmware breaks it, copy a fresh `curl` from DevTools and diff against the script's payload.
- All session tokens live in `.env`, which is gitignored. Never commit it.

## License

[MIT](LICENSE.md)
