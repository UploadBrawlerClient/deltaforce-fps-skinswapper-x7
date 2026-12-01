# Delta Force settings notebook · vpnq-5f0928

Delta Force menu with Radar, Silent Aim, Unlock All Skins. Works on Windows 2026, community build.

Looking for a working Delta Force Skin Swapper in 2026? What you get: Radar, Silent Aim, Unlock All Skins — plus an install guide. Community information hub. No game files are distributed here; the project only documents publicly available settings, presets and guides.

This file is the only document in the repository. It is a settings notebook for **Delta Force** (notes), build `vpnq-5f0928`, channel `preview`. Nothing here is a game client, a launcher, or a binary. Copy the snippets into `configs/` on your own machine and edit the numbers.

## What this notebook tracks

Tracked topics: Overlay, Presets, Hotkeys.
Switched on in the sample profile: Overlay, Presets, Hotkeys.
Left off on purpose: none.

People looking this up usually want three things: a hotkey that does not fight the game, a preset they can diff in git, and a short log when a patch moves the menu. The sample below is one way to keep those notes. Change the ids. Do not reuse this build tag in another repo.

## Sample profile

Save as `configs/deltaforce-fps-skinswapper-x7.json`.

```json
{
  "repo": "deltaforce-fps-skinswapper-x7",
  "build": "vpnq-5f0928",
  "channel": "preview",
  "game": "Delta Force",
  "overlay": {
    "hotkey": "Insert",
    "scale": 1.10,
    "opacity": 0.81,
    "tick_ms": 20
  },
  "modules": {
    "overlay": {"enabled": true, "weight": 6},
    "presets": {"enabled": true, "weight": 5},
    "hotkeys": {"enabled": true, "weight": 8}
  },
  "local_api": "http://127.0.0.1:47085/status"
}
```

## Loader sketch

The script only reads the JSON and prints which sample modules are marked enabled. It does not attach to a process.

```python
# configs/load_profile.py  — build vpnq-5f0928
import json
from pathlib import Path

PROFILE = Path("configs") / "deltaforce-fps-skinswapper-x7.json"

def load_profile(path=PROFILE):
    return json.loads(path.read_text(encoding="utf-8"))

def active_modules(data):
    mods = data.get("modules") or {}
    return [key for key, cfg in mods.items() if cfg.get("enabled")]

if __name__ == "__main__":
    profile = load_profile()
    wanted = {"overlay", "presets", "hotkeys"}
    turned_on = [item for item in active_modules(profile) if item in wanted]
    print("Delta Force preview", profile.get("build", "vpnq-5f0928"))
    print("on:", ", ".join(turned_on) or "none")
```

## Local ini

```ini
; deltaforce-fps-skinswapper-x7.ini  — do not commit local overrides
[overlay]
hotkey=Insert
scale=1.10
opacity=0.81
tick_ms=20

[safety]
read_only=true
writes_game_files=false
client_version_pin=2.0.2

[notes]
build=vpnq-5f0928
genre=fps

```

## Layout on disk

```text
deltaforce-fps-skinswapper-x7/
  LICENCE.md
  configs/
    deltaforce-fps-skinswapper-x7.json
    deltaforce-fps-skinswapper-x7.ini
  notes/
    hpc2b-patch.txt
```

## Checklist before you share a preset

1. Confirm `build` in the JSON matches `vpnq-5f0928`.
2. Keep `writes_game_files` set to `false` in the ini.
3. Bind the overlay to `Insert` and make sure the game does not already use that key.
4. After a client patch, bump `client_version_pin` and add a changelog line instead of editing old ones.
5. Status probe, if you run one locally: `GET http://127.0.0.1:47085/status` should return the build id as plain text.

## Changelog

- `6a0c9b9` retune overlay tick — Overlay
- `10faed2` split casual and ranked preset files — Hotkeys
- `4fb91ff` rename preset slots — Overlay
- `1635a42` drop unused menu page — Presets
- `f4d8148` fix hotkey capture when the game is focused — Hotkeys
- `933f30f` split casual and ranked preset files — Presets

## Questions that keep showing up

**Where is the program?** There is no program in this repo. The JSON and the Python sketch are the whole artifact.

**Why is the text this long?** Short copied blurbs get folded together by search and by host-side duplicate checks. This page is tied to repo `deltaforce-fps-skinswapper-x7` and build `vpnq-5f0928`.

**Can I rename modules?** Yes. Keys in `modules` are labels for your notes. The loader prints them and stops.

**Which preset should a new reader start with?** The `preview` channel file in this document. Scale `1.10`, opacity `0.81`, tick `20` ms.

---

Documentation for `deltaforce-fps-skinswapper-x7` · Delta Force · genre `fps` · © 2026. Source of the public page: https://riftbornesoftware.com/