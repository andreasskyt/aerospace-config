# AeroSpace Config

Min [AeroSpace](https://github.com/nikitabobko/AeroSpace) tiling window manager config til macOS. Optimeret til dansk tastatur. Alle genveje bruger ⌥ (Option/Alt).

## Installation

1. **Installer Homebrew** (spring over hvis du har det):
   ```sh
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

2. **Installer AeroSpace:**
   ```sh
   brew install --cask nikitabobko/tap/aerospace
   ```

3. **Hent configen** (AeroSpace læser `~/.aerospace.toml`). Hvis du allerede har en config, bliver den gemt som backup:
   ```sh
   git clone https://github.com/andreasskyt/aerospace-config.git ~/aerospace-config
   [ -f ~/.aerospace.toml ] && mv ~/.aerospace.toml ~/.aerospace.toml.backup
   cp ~/aerospace-config/aerospace.toml ~/.aerospace.toml
   ```

4. **Start AeroSpace** fra Programmer. Første gang beder den om adgang under *Systemindstillinger > Anonymitet og sikkerhed > Tilgængelighed*. Slå den til, og genstart AeroSpace.

Den starter selv ved login fremover.

## Workspaces

Apps lander automatisk i deres workspace, når de åbnes.

| Genvej | Workspace | Apps |
|---|---|---|
| ⌥C | Code | Cursor, VS Code |
| ⌥B | Browser + AI | Chrome, Claude, ChatGPT |
| ⌥N | Notion | Notion, Attio |
| ⌥M | Messaging + musik | Slack, WhatsApp, Beskeder, Spotify |
| ⌥O | Obsidian | Obsidian |
| ⌥W | Terminal | Warp |
| ⌥Z | Zoom | Zoom |
| ⌥F | Filer | Finder, Typora, QuickTime, TextEdit, Preview |
| ⌥E | Excalidraw | ExcalidrawZ |

Har du ikke en af apps'ene, gør det ingenting. Reglen bliver bare aldrig brugt.

## Genveje

| Genvej | Gør |
|---|---|
| ⌥J / ⌥K / ⌥I / ⌥L | Fokus venstre / ned / op / højre |
| ⌥⇧J / ⌥⇧K / ⌥⇧I / ⌥⇧L | Flyt vindue venstre / ned / op / højre |
| ⌥⇧ + bogstav | Flyt vindue til workspace (fx ⌥⇧B) |
| ⌥A | Skift mellem accordion og tiles |
| ⌥- / ⌥= | Gør vindue mindre / større |
| ⌥Enter | Åbn ny Warp |
| ⌥Tab | Forrige workspace |
| ⌥⇧Tab | Flyt workspace til næste skærm |
| ⌥S | Service mode (se nedenfor) |

**Service mode** (tryk ⌥S, derefter):

| Tast | Gør |
|---|---|
| Esc | Genindlæs config |
| R | Nulstil layout |
| F | Skift floating / tiling |
| B | Balancér vinduesstørrelser |
| L | Nulstil + balancér (godt efter skærmskift) |
| Backspace | Luk alle vinduer undtagen det aktive |
| J / K / I / D | Gruppér med vindue til venstre / ned / op / højre |

## Godt at vide

- Linjen `exec-on-workspace-change` sender workspace-skift til [SketchyBar](https://github.com/FelixKratz/SketchyBar) (min menulinje). Uden SketchyBar gør den intet, så den kan bare blive stående.
- Loom, CapCut og Handy flyder frit og bliver ikke tilet.

## Opdatering

Hent den nyeste version:
```sh
cd ~/aerospace-config && git pull && cp aerospace.toml ~/.aerospace.toml
```
Tryk derefter ⌥S og Esc for at genindlæse.
