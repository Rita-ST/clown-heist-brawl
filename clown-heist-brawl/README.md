# Clown Heist Brawl

A pixel-art fighting game for the browser. The evil clown **Grinmaster** and his gang are planning to rob the City Bank, and you have to stop them.

**Play it:** https://rita-st.github.io/clown-heist-brawl/

## Features

- **4 fighters:** Brawler, Ninja, Bomber and Knight, each with different stats
- **Ways to fight:** punch, kick, sword, bombs, block and dodge roll. Punch, Punch, Kick does a Spin Kick combo
- **Easy mode:** endless rounds against a street thug and clown bots
- **Hard mode:** a 3-level story
  1. The Alley: Twitch, the sidekick
  2. Circus Warehouse: Big Bruno, Knife Lola and Bouncy Bob
  3. City Bank: Grinmaster, with a vault timer and a phase 2
- **The witch** (Hard mode) casts Cage, Teleport, Heal and Freeze with magic
- **Shop** between levels: bombs, max health, a sharper sword, magic
- **Controls:** keyboard on a computer, a glass joystick and buttons on a phone
- **Installable:** works as an app on the home screen and plays offline

## Controls (keyboard)

| Key | Action |
|---|---|
| A / D or arrows | Move |
| W, Up or Space | Jump |
| S or Down (hold) | Block |
| J / K / L | Punch / Kick / Sword |
| U | Throw bomb |
| Shift or O | Dodge |
| 1 2 3 4 | Witch spells (Hard) |
| P or Esc | Pause |

## Install on a phone

- **Android (Chrome):** open the game link and tap **Install app** on the title screen, or use the browser menu and pick *Add to Home screen*.
- **iPhone (Safari):** open the link, tap **Share**, then **Add to Home Screen**.

## Files

- `index.html`: the whole game (HTML, CSS and JavaScript, with no libraries)
- `manifest.webmanifest`: app name, icons and colours for installing
- `sw.js`: service worker that keeps the game playable offline
- `icons/`: app icons

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000
