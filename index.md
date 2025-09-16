Ah — now you’re introducing a third player: **`find`**.
It’s in a different league than `cat` or `curl`.

---

### `find`

* Purpose: **search for files and directories** in your local filesystem by path and conditions.

* It doesn’t read file contents by default; it just locates them.

* Example:

  ```bash
  find assets -name "theta.json"
  ```

  → Scans through the `assets/` directory tree and prints the path if `theta.json` exists.

* You can chain it with other commands:

  ```bash
  find assets -name "theta.json" -exec cat {} \; | jq 'keys | length'
  ```

  → First locate `theta.json`, then `cat` its contents, then pipe into `jq`.

---

### Side-by-side

| Command | Domain            | What it does                                         | Example in your case                               |
| ------- | ----------------- | ---------------------------------------------------- | -------------------------------------------------- |
| `cat`   | Local file access | Reads contents of a local file                       | `cat assets/theta.json`                            |
| `curl`  | Network request   | Fetches contents via HTTP (from localhost or remote) | `curl -sS http://127.0.0.1:5003/assets/theta.json` |
| `find`  | Filesystem search | Locates files or directories matching criteria       | `find . -name "theta.json"`                        |

---

So:

* Use **`find`** when you’re not sure where a file is.
* Use **`cat`** when you know the path.
* Use **`curl`** when the file is being served over HTTP.


---

# A
Progress! 🎉 The Admin page is alive (green “Init OK”), and it’s showing exactly what your **seed files** contain:

* θ keys = 3 (from `static/theta.json`)
* Σ days/edges = 0 (your `grafts/reports/sigma.json` is still empty)
* ΔS rows = 0 (you just wrote ΔS; good!)
* Site map = 1 page, 4 JS, 2 CSS (from `static/site_map.json`)

Two quick fixes to see real numbers:

---

## 0) Make sure you’re running the right helper script

In the `ukubona-min-fix` folder I shipped a script called **`oo.sh`** (two o’s), not `ooo.sh`.

```bash
# terminal A — run the server
bash run.sh

# terminal B — smoke checks (use oo.sh, not ooo.sh)
bash oo.sh
```

If you still see the `NotOpenSSLWarning`, it’s harmless and only appears when a Python script runs. It won’t affect the curls or the UI.

---

## 1) Seed Σ (so you see days & strong edges)

You already seeded ΔS. Now seed a tiny Σ file:

```bash
# from ukubona-min-fix root
source .venv/bin/activate

python - <<'PY'
import json, pathlib
p = pathlib.Path("grafts/reports/sigma.json")
doc = {
  "n_days": 30,
  "columns": ["A","B","C"],
  "correlation": [
    [ 1.00,  0.65, -0.10],
    [ 0.65,  1.00,  0.42],
    [-0.10,  0.42,  1.00]
  ],
  "covariance": [
    [1.0, 0.3, -0.02],
    [0.3, 1.0,  0.12],
    [-0.02,0.12, 1.0]
  ]
}
p.write_text(json.dumps(doc, indent=2))
print("wrote", p)
PY
```

Then refresh `/admin` (or click “Refresh page data”). You should see:

* **Σ — Covariance Window**: 30 days
* **Σ — Strong Edges**: 2 (pairs with |ρ| ≥ 0.30)

---

## 2) Seed ΔS (you already did, but here’s the complete block)

If you want badges and KM chips:

```bash
source .venv/bin/activate

python - <<'PY'
import json, pathlib
base = pathlib.Path("grafts/reports")
(base/"e_and_sigma.json").write_text(json.dumps([
  {"graft_kind":"policy","context":"Alpha vs Beta","cohort":"donor","e_F":0.27},
  {"graft_kind":"policy","context":"Gamma","cohort":"nondonor","e_F":0.12}
], indent=2))
(base/"survival_curves.json").write_text(json.dumps({
  "policy": [{"t":0,"S":1.0},{"t":7,"S":0.92},{"t":14,"S":0.88},{"t":21,"S":0.85}]
}, indent=2))
print("wrote ΔS files under", base)
PY
```

Refresh `/admin`: you’ll see ΔS rows with **WARN/CRIT** badges and a **KM pill**.

---

## 3) If you already have real JSONs, just copy them in

From your big app into the minimal one:

```bash
# from ukubona-min-fix root
cp -f ../dt-h-001/static/theta.json static/theta.json
cp -f ../dt-h-001/grafts/reports/sigma.json grafts/reports/sigma.json
cp -f ../dt-h-001/grafts/reports/e_and_sigma.json grafts/reports/e_and_sigma.json
cp -f ../dt-h-001/grafts/reports/survival_curves.json grafts/reports/survival_curves.json
```

Reload `/admin`.

---

## 4) Notes on the warnings & “python: command not found”

* If you see `python: command not found`, make sure you’ve activated the venv:

  ```bash
  source .venv/bin/activate
  ```
* The `NotOpenSSLWarning` comes from `urllib3` on macOS with LibreSSL. It’s just noisy, not fatal. If it bugs you:

  ```bash
  PYTHONWARNINGS=ignore::urllib3.exceptions.NotOpenSSLWarning python tools/crawl_site.py --url "$UKB_SITE_URL" --out static/site_map.json
  ```

---

If you want, I can fold this **admin.js** pattern back into `dt-h-001` so your full app benefits from the same bulletproof loading (and we can keep this minimal project as a smoke-test harness).

# B
# C

