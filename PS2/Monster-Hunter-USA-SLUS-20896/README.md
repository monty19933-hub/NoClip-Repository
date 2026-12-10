# Monster Hunter (USA) — Out-of-Bounds & Exploration Cheats

- **System / Emulator:** PlayStation 2 — **PCSX2** (tested on PCSX2 v2.6.3)
- **Game Serial:** `SLUS-20896`
- **PCSX2 CRC:** `0EF16A99`
- **Expected Cheat Filename:** `SLUS-20896_0EF16A99.pnach`

---

## Downloads

### Recommended: All-in-One Pack (Toggle Each Cheat Individually in PCSX2)
- **[Download `SLUS-20896_0EF16A99.pnach`](https://raw.githubusercontent.com/monty19933-hub/NoClip-Repository/main/PS2/Monster-Hunter-USA-SLUS-20896/SLUS-20896_0EF16A99.pnach)** ([view file](SLUS-20896_0EF16A99.pnach))

> Every cheat inside the all-in-one `.pnach` is completely self-contained and shows up as its own checkbox in PCSX2 under **Game Properties → Cheats**, so you can turn any combination on or off at will without renaming files.

### Individual Standalone `.pnach` Files
If you only want a single cheat, download its file below and rename it to `SLUS-20896_0EF16A99.pnach` (or paste its `[...]` block into your existing `SLUS-20896_0EF16A99.pnach`):

| Cheat | Download | View |
| :--- | :--- | :--- |
| **No-Clip (Toggle L3+R3, Fly L2/L1+L2)** | [Download `No-Clip.pnach`](https://raw.githubusercontent.com/monty19933-hub/NoClip-Repository/main/PS2/Monster-Hunter-USA-SLUS-20896/individual/No-Clip.pnach) | [View](individual/No-Clip.pnach) |
| **Go To Town Offline (Minegarde)** | [Download `Go-To-Town-Offline.pnach`](https://raw.githubusercontent.com/monty19933-hub/NoClip-Repository/main/PS2/Monster-Hunter-USA-SLUS-20896/individual/Go-To-Town-Offline.pnach) | [View](individual/Go-To-Town-Offline.pnach) |
| **God Mode (Infinite HP & Stamina)** | [Download `God-Mode.pnach`](https://raw.githubusercontent.com/monty19933-hub/NoClip-Repository/main/PS2/Monster-Hunter-USA-SLUS-20896/individual/God-Mode.pnach) | [View](individual/God-Mode.pnach) |
| **One-Hit Kill (Monsters)** | [Download `One-Hit-Kill.pnach`](https://raw.githubusercontent.com/monty19933-hub/NoClip-Repository/main/PS2/Monster-Hunter-USA-SLUS-20896/individual/One-Hit-Kill.pnach) | [View](individual/One-Hit-Kill.pnach) |
| **Instant Quest Complete (SELECT+L1+R1)** | [Download `Instant-Quest-Complete.pnach`](https://raw.githubusercontent.com/monty19933-hub/NoClip-Repository/main/PS2/Monster-Hunter-USA-SLUS-20896/individual/Instant-Quest-Complete.pnach) | [View](individual/Instant-Quest-Complete.pnach) |

---

## What Each Cheat Does & How to Use It

### 1. No-Clip (`No-Clip (Toggle L3+R3, Fly L2/L1+L2)`)
Lets you explore anywhere out of bounds in villages, Minegarde Town, and every quest zone.
- **Disables:** player wall collision, slope pushback, floor clamping, area-exit transition triggers, and camera wall/sphere/floor collision so the camera follows you cleanly through geometry.
- **Controls:**
  - **`L3 + R3`** *(or fallback **`L1 + L2 + R1 + R2`**)* — Toggle No-Clip **ON / OFF** (plays the in-game confirm chime when turning ON, cancel chime when turning OFF).
  - **Hold `L2`** — Fly **UP**.
  - **Hold `L1 + L2`** — Fly **DOWN**.
  - **Hold `R1` or `R2` while flying** (`L2` / `L1 + L2`) — Fast vertical speed (2.5×).
  - **Hold `R2` alone** — Normal running/sprinting (never moves you vertically).
- **Tip:** Toggle No-Clip **OFF** whenever you want to walk through a normal area exit to load the next zone.

### 2. Go To Town Offline (`Go To Town Offline (Minegarde)`)
Unlocks the original online **Minegarde Town** completely offline — no DNAS check, network adapter, or private server required.
- **What you can explore:** Minegarde Town Gate, Marketplace/Square, Tavern, and Guest House, with working area transitions and Town music.
- **How to use:**
  1. Load your save file as normal.
  2. On the mode select screen, pick **Town Mode** ("Go To Town") to spawn directly into Minegarde Town.
  3. Picking **Play Offline** still loads **Kokoto Village** normally.

### 3. God Mode (`God Mode (Infinite HP & Stamina)`)
Built for stress-free exploration and sprinting across maps.
- Blocks all negative HP deltas to the player (including one-shot fatal attacks from endgame monsters).
- Locks **Current HP**, **Recoverable Red HP**, and **Stamina** to their maximums every frame for infinite sprinting, dodging, and blocking.

### 4. One-Hit Kill (`One-Hit Kill (Monsters)`)
Clears enemies out of the way instantly when rushing through quests to unlock new areas.
- Any hit dealing `> 0` damage immediately sets the monster's HP to `0`.
- Preserves normal death animations, carves, quest kill credit, and scripted boss HP=1 safeguards.
- Uses an overlay signature check so it only patches the Quest Overlay while on a quest and never modifies Village/Town code.

### 5. Instant Quest Complete (`Instant Quest Complete (Press SELECT+L1+R1)`)
Lets you finish any quest on demand to unlock higher-star quests and new maps quickly.
- **Controls:** Press **`SELECT + L1 + R1`** during any active quest.
- Plays a confirm chime, triggers Capcom's official Quest Clear sequence (**Main Objective Completed → Quest Cleared! → Rewards → Village/Town**), and shortens the 60-second victory countdown down to ~3.5 seconds.
- Awards normal quest clear credit, Zenny, and reward box items so village progression unlocks properly.

---

## Installation (PCSX2)

1. Download **`SLUS-20896_0EF16A99.pnach`** (right-click the download link → **Save link as…** if your browser opens it as text).
2. Place `SLUS-20896_0EF16A99.pnach` inside your PCSX2 **`cheats`** folder:
   - Default Windows path: `Documents\PCSX2\cheats\SLUS-20896_0EF16A99.pnach`
3. In PCSX2:
   - Enable cheats globally under **Settings → Emulation → Enable Cheats** (or per-game under **Properties → Summary → Enable Cheats**).
   - Right-click **Monster Hunter** in your game list → **Properties → Cheats**.
   - Check the box next to each cheat you want enabled.
4. Launch the game — PCSX2's on-screen notification should confirm the active cheat patches on boot.
