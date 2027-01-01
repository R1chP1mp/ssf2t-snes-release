# Super Street Fighter II Turbo — SNES Port

<p align="center">
  <img src="docs/logo.png" width="480" alt="Super Street Fighter II Turbo title logo">
</p>

A patch that turns the SNES **Super Street Fighter II: The New Challengers** (US) into arcade
**Super Street Fighter II Turbo**. It adds Turbo's hit data, timing, moves and juggles, the Super meter
and Super Combos, throw tech, the Turbo CPU, and **Akuma**, as the secret boss and as a playable
fighter. It keeps the SNES game's own look, feel, star speed settings and English text.

- **Two builds:** a standard **SPC** build and an **MSU-1** build with CD-quality arcade music.
- **Hardware targets:** SD2SNES / FXPak Pro and MiSTer; developed and tested in Mesen 2. The patched ROM is 8 MB (64 Mbit).
- **Distributed as a BPS patch only.** No ROMs are included; you need your own clean US ROM.

Also by RichPimp: [*Street Fighter II* Arcade Restoration](https://github.com/R1chP1mp/sf2-snes-release) · [*Street Fighter II Turbo* Arcade Restoration](https://github.com/R1chP1mp/sf2t-snes-release) · [*Super Street Fighter II* Arcade Restoration](https://github.com/R1chP1mp/ssf2-snes-release).

<p align="center">
  <img src="docs/title.png" width="384" alt="Title screen with TURBO">
  <img src="docs/fight.png" width="384" alt="Ryu's Super Combo against Ken, with PORTRAITS on">
</p>

---

## Contents

- [Features at a glance](#features-at-a-glance)
- [Features in detail](#features-in-detail)
- [Fixes](#fixes)
- [Not included](#not-included)
- [Download and patching](#download-and-patching)
- [Credits](#credits)

---

## Features at a glance

| Area | What's new |
|---|---|
| 🥊 **Gameplay** | Turbo hit data, damage, dizzy and timing · Juggles with a combo counter · Throw tech · Proximity guard |
| ⚡ **Super Combos** | Super meter and every character's Super Combo, with the arcade freeze, afterimages and KO finish |
| 👹 **Akuma** | Secret boss with the Raging Demon entrance, and playable with his full arcade move set |
| 🧓 **Old versions** | The original Super SF2 versions of every fighter, selectable in every mode |
| 🤖 **CPU** | The computer plays from the arcade's own Turbo scripts: all 16 fighters and Akuma |
| 🎮 **Game modes** | No bonus stages, as in the arcade · **Expert Battle**: 16 fighters plus Akuma |
| 🖼️ **Presentation** | Turbo character select and VS screens · Faces beside the life bars (PORTRAITS option) · Classic Super SF2 colours (CLASSIC COLORS option) · Arcade attract mode · Turbo endings and staff credits · Uncensored defeated portraits |
| 🎵 **Sound & music** | Round-start announcer · Arcade KO cries · Low-health songs with a MUSIC option · Seamless round breaks · Akuma's theme |
| 💿 **MSU-1** | CD-quality arcade music, with heavy-damage tracks |

---

## Features in detail

### 🥊 Gameplay (arcade Turbo rules)

- **Hit data:** Turbo's hit data, dizzy and chip damage for all 16 characters, with the arcade's damage formula and defence table.
- **Moves:** each character's new Turbo moves, timing and throws, checked tick by tick and over a range of distances against the arcade, and the throws against all 17 opponents.
- **Juggles:** Turbo's juggle rules, with a combo counter.
- **Throws and guarding:** throw tech (half damage, land on your feet; air throws too), Turbo proximity guard, and reversals off air-reset landings.
- **Speed:** the SNES star speed settings (0–3 stars) are kept, with less slowdown at 1–3 stars.

### ⚡ Super meter and Super Combos

- **The meter** fills on specials and on normal hits and blocks, flashes SUPER in the arcade's shades when full, and resets each round.
- **Every character's Super Combo**, with the arcade's freeze, afterimages, streak lines and start sound, its cancel window, and the KO finish backdrop and text.
- **The CPU uses Super Combos too.**

### 👹 Akuma

- **Secret boss:** under the arcade's conditions he replaces M. Bison in match 12, with the Raging Demon entrance, his arcade AI and his own theme.
- **Playable in every mode:** put the cursor on Ryu, hold Select and press Fierce. He has his full arcade move set and no Super Combo (as in the arcade), his arcade voices, and his own portrait, ending, walk back, win pose and win quote.

### 🧓 Old versions and colours

- **Old (Super SF2) versions, in every mode:** hold Select and press Jab. They use the original SNES moves and colours, with no meter, Super Combos or throw tech, and were compared move by move with the original game.
- **Turbo colours** on the Jab button (with CLASSIC COLORS off, below).
- **Classic colours:** the OPTION MODE line **CLASSIC COLORS** (both builds), **OFF** (default) or **ON**. With ON, the Jab button gives your fighter the classic Super SF2 colours, with the Turbo moves, and every computer fighter wears the classic colours too. The big portraits, demo fights, ranking and credits follow it. Akuma keeps his own colour. With OFF, Jab gives Turbo's colours and computer fighters wear random ones.

### 🤖 CPU

- The computer plays from the arcade's own Turbo scripts, all 16 fighters and Akuma: every attack, approach and reaction, picked the way the arcade picks them.
- The difficulty settings are the SNES game's own.
- Computer fighters wear one of the eight colours at random, as in the arcade (M. Bison keeps his own), or all wear the classic Super SF2 colours with CLASSIC COLORS on.

### 🎮 Game modes

- **No bonus stages**, as in the arcade.
- **Expert Battle** (new title-menu line): all 16 fighters, then Akuma as a 17th fight, with an ending grade.
- **Group Battle and Tournament Battle** take Akuma and the Old versions too, and the computer can draw Akuma there.
- **Versus Battle** keeps a record of its own for Akuma on the RESULT screen.
- Tournament Battle keeps its HANDICAP VS screen.

### 🖼️ Presentation

<p align="center">
  <img src="docs/select.png" width="384" alt="Turbo-style player select over the world map">
  <img src="docs/vs.png" width="384" alt="Turbo VS screen with SPEED">
  <img src="docs/win_quote.png" width="384" alt="Ryu's win quote over Cammy's defeated portrait">
  <img src="docs/option_mode.png" width="384" alt="Option Mode with the MUSIC, PORTRAITS and CLASSIC COLORS lines">
</p>

| Feature | Description |
|---|---|
| **Character select** | Turbo style: world map with halo, 8 × 2 grid, full portraits, and the plane flying flag to flag |
| **VS screen** | Turbo's, with the arcade animations, "SPEED : TURBO n" and the logo sound |
| **Attract mode** | Arcade intro cut-ins, "Here comes a new challenger", demo fights in the arcade's order, and TURBO on the opening screen |
| **Endings** | Each character's Turbo ending illustration, and Turbo's arcade staff credits in the end rolls |
| **Defeated portraits** | Uncensored on the win and continue screens |
| **Status-bar portraits** | Each fighter's face under the life bar, as in the arcade (OPTION MODE **PORTRAITS**, below) |

**PORTRAITS option** (OPTION MODE, both builds): **OFF** (default) or **ON**. With ON, each fighter's face sits
under the life bar, as in the arcade. The SNES can show 128 sprites at once and the game already uses nearly
all of them, so with ON some stage sprites give way: no breakable crates, barrel or statues, no cyclist on
Chun-Li's stage, one fewer dance pose for Dee Jay's dancers and Balrog's showgirls, and on the busiest Super
Combo frames the afterimages give way first.

### 🥋 Animation

- **New Turbo move frames,** taken from the GBA *Revival* port for every character except M. Bison, and for Akuma.
- **The arcade's walk-back animations** for 11 fighters and Akuma.

### 🎵 Sound and music

- **Announcer:** "Round… One / Two / Three… Fight!" and "Final Round… Fight!", using arcade QSound clips.
- **KO cries:** the arcade's whole KO cries.
- **Super sounds:** the Super start sound and the Super KO sound, with the loser's whole KO cry.
- **Low-health ("pinch") songs** from the arcade. The OPTION MODE **MUSIC** line (SPC build) chooses **ARCADE** (default) or **NORMAL**, the SNES speed-up.
- **Seamless round breaks:** the stage theme plays on between rounds.
- **New music:** the arcade intro song, the Turbo character select theme (MSU-1 tracks already had it), and Akuma's theme and low-health song. In the SPC build the select theme and Akuma's songs play on the arcade's own instruments.

### 💿 MSU-1 build

- CD-quality arcade music as MSU-1 tracks. Sound effects and voices stay on the SNES sound chip.
- **Heavy-damage tracks** (65–80) take over at low health, following the arcade's rule. Akuma's theme is track 15 and his heavy-damage track is 81.
- Without an MSU-1, or with a track missing, the game plays the SNES music.
- **Music tracks:** included in the MSU-1 zip on the [Releases](https://github.com/R1chP1mp/ssf2t-snes-release/releases/latest) page, or download them from [archive.org](https://archive.org/details/super-street-fighter-ii-turbo-snes-msu).

---

## Fixes

Bugs in the original SNES release that this patch fixes:

| Original SNES behaviour | Now |
|---|---|
| A CPU fighter on the left side walked with the wrong animation | Matches the arcade |
| The continue-screen KO cry played at the wrong pitch | The arcade cry |
| No REVERSAL for a special on an air-reset landing | Given, as in the arcade |
| Walking back played the forward walk in reverse | The arcade's walk-back images |
| Defeated portraits censored | Uncensored |

---

## Not included

- **The arcade's button codes** for the Old versions and Akuma; Select-based picks replace them.
- **The arcade's Turbo speed settings;** the SNES stars are kept.
- **M. Bison's gold statues** in the Akuma boss fight, left out for ROM space.
- **The arcade's staff roll slideshow;** the SNES staff roll is kept, with Turbo's credits and each character's arcade ending still.

---

## Download and patching

Get the latest version from the **[Releases page](https://github.com/R1chP1mp/ssf2t-snes-release/releases/latest)**:

| File | For |
|---|---|
| `Super.Street.Fighter.II.Turbo.vX.Y.zip` | Standard edition: BPS patch and readme |
| `Super.Street.Fighter.II.Turbo.vX.Y.MSU-1.zip` | MSU-1 edition: BPS patch, readme, `.msu` file and the music tracks |
| `Super.Street.Fighter.II.Turbo.RHDN.zip` | Both patches and both readmes, without the music tracks |

**ROM to patch** (No-Intro: *Super Street Fighter II (USA)*): 4,194,304 bytes, no copier header, CRC32 `F16D5CE9`, SHA-1 `8E67787988024503C4ADEADD5FE50A340AA860D7`.

**How to patch:** open [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/), pick your clean ROM and the `.bps` file, apply, and save the result as `.sfc`. [Floating IPS (Flips)](https://github.com/Alcaro/Flips) works offline. BPS checks the source ROM, so if patching fails, your ROM is not the one listed above. The `readme.txt` in each zip has the full steps, and the MSU-1 setup.

No ROMs are included or distributed here.

---

## Credits

- **SNES port:** RichPimp, © 2026
- New Turbo move frames adapted from the GBA *Super Street Fighter II Turbo Revival*.
- **Seamless round breaks:** technique learned from joflof's *Street Fighter Alpha 2* SNES Enhanced Edition.
- *Super Street Fighter II Turbo* © Capcom. This is an unofficial fan patch, not affiliated with or endorsed by Capcom or Nintendo.
