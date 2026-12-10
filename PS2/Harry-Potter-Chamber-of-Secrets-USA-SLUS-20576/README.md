# Harry Potter and the Chamber of Secrets (USA) — PCSX2 Cheats & No-Clip Mod

- **Platform:** PlayStation 2 (PCSX2)
- **Game ID:** `SLUS-20576`
- **ELF CRC:** `C5473413`
- **Target File Name:** `SLUS-20576_C5473413.pnach`

---

## Downloads

| Cheat / Mod | What It Does | Controls | Download |
| :--- | :--- | :--- | :--- |
| **All-in-One Pack** *(Recommended)* | All 3 cheats in a single `.pnach` file — enable or disable each cheat individually in PCSX2 | See below | [Download `SLUS-20576_C5473413.pnach`](https://raw.githubusercontent.com/monty19933-hub/NoClip-Repository/main/PS2/Harry-Potter-Chamber-of-Secrets-USA-SLUS-20576/SLUS-20576_C5473413.pnach) |
| **No-Clip (Toggle & Fly)** | Disables walls, floors, barriers, gravity, and camera wall collision (zero screen or control inversion) with free vertical flight | `L3 + R3` (or `SELECT + R3`) toggle · `L2` fly up · `L1 + L2` fly down · `R1`/`R2` while flying = 3x speed | [Download `No-Clip.pnach`](https://raw.githubusercontent.com/monty19933-hub/NoClip-Repository/main/PS2/Harry-Potter-Chamber-of-Secrets-USA-SLUS-20576/individual/No-Clip.pnach) |
| **God Mode (Infinite Health & Invulnerability)** | Harry takes zero damage from enemies, spells, falls, or hazards, cannot die, and keeps full health at all times | Always active when enabled | [Download `God-Mode.pnach`](https://raw.githubusercontent.com/monty19933-hub/NoClip-Repository/main/PS2/Harry-Potter-Chamber-of-Secrets-USA-SLUS-20576/individual/God-Mode.pnach) |
| **One-Hit Kill (Enemies & Duelists)** | Any damaging spell or hit from Harry instantly defeats enemies and duel opponents in one hit (Harry stays safe) | Always active when enabled | [Download `One-Hit-Kill.pnach`](https://raw.githubusercontent.com/monty19933-hub/NoClip-Repository/main/PS2/Harry-Potter-Chamber-of-Secrets-USA-SLUS-20576/individual/One-Hit-Kill.pnach) |

> **Using an individual file?** Download it and rename it to **`SLUS-20576_C5473413.pnach`** inside your PCSX2 `cheats` folder. If you want more than one cheat, use the **All-in-One Pack** so you can toggle each cheat independently inside PCSX2's **Cheats** tab.

---

## Installation (PCSX2)

1. Download **`SLUS-20576_C5473413.pnach`** (or rename any individual `.pnach` file to `SLUS-20576_C5473413.pnach`).
2. Copy it into your PCSX2 **`cheats`** folder (for example `Documents\PCSX2\cheats\SLUS-20576_C5473413.pnach`).
3. In PCSX2, open **Settings → Emulation** (or right-click the game → **Properties → Summary**) and check **Enable Cheats**.
4. Right-click **Harry Potter and the Chamber of Secrets** → **Properties → Cheats** and enable the cheats you want.
5. Launch the game (**select the `.bin` file** in PCSX2 if using a BIN/CUE CD image).

---

## Controls & Usage

### No-Clip (Toggle & Fly)
- **`L3 + R3`** *(click both analog sticks together)* — Toggle No-Clip **ON / OFF**
  - Fallback combo: **`SELECT + R3`**
- **Left Analog Stick** — Move Harry horizontally right through walls, locked doors, floors, ceilings, and out-of-bounds areas (standard camera-relative controls, no inversion!)
- **Right Analog Stick** — Rotate camera normally (camera passes smoothly through walls/floors without flipping or snapping)
- **Hold `L2`** — Fly **UP** (game's first-person look / L1 lock inputs are cleanly masked while flying)
- **Hold `L1 + L2`** — Fly **DOWN**
- **Hold `R1` or `R2` while holding `L2`** — **3× Fast Vertical Flight** (`R1` or `R2` alone never move Harry vertically)
- Release `L2` — Hover in place with zero gravity

### God Mode
- Always active while enabled: Harry takes zero damage from spells, enemies, hazards, and falls, cannot die, and keeps full HP at all times.

### One-Hit Kill
- Always active while enabled: any damaging hit from Harry drops any enemy or duel opponent's HP straight to 0 cleanly without harming Harry.

---

## Technical Notes

- **Verified on:** `SLUS-20576` (`Harry Potter and the Chamber of Secrets (USA)`, ELF CRC `C5473413`) in PCSX2.
- **No-Clip hooks:**
  - `0x004C17D4` (`libpad` wrapper) — captures active-high DualShock 2 button state and masks both digital bits and analog pressure bytes (`+0x1C` L1, `+0x1E` L2) while flying so `L2`/`L1+L2` never trigger first-person mode or camera lock.
  - `0x002B9F5C` (`CThingCharacterHarry::Update` → `CMotionController::Update`) — toggles built-in `Connectivity::Resolve` collision bypass (`0x005A6A24`), zeroes vertical gravity/fall velocity, and handles smooth vertical flight (`6.0` / `18.0` cm per frame) with level-reload Y re-latching.
  - `0x002FAB48` & `0x002FF018` (`CameraCollide1` / `CameraCollide2`) — disables camera wall/floor clipping while No-Clip is active without modifying the camera's orientation matrix (eliminating screen or control inversion).
- **God Mode hooks:** `0x002C0738` (`CThingCharacterHarry::TakeDamage`), `0x002C06D8` (`CThingCharacterHarry::SetHealth`), and `0x00353400` (`CThingCharacter::Die`, filtered to `g_pHarry` at `0x00547590`).
- **One-Hit Kill hook:** `0x003532F8` (`CThingCharacter::ModifyHealth`) — amplifies negative HP changes to `-99999.0f` for all non-Harry characters (`s0 != *(0x00547590)`).
