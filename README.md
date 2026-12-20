<p align="center">
  <img src="https://vellbdo.com/assets/vell-logo.png" alt="Vell" width="360">
</p>

<p align="center">
  <b>Complete your Black Desert Online knowledge.</b><br>
  A free Windows app that finds the knowledge you are missing, plans the shortest route to get it and guides you in game, step by step.
</p>

<p align="center">
  <a href="https://github.com/vellbdo/vell/releases/latest/download/Vell-Setup.exe"><b>Download Vell</b></a>
  &nbsp;·&nbsp;
  <a href="https://vellbdo.com">Website</a>
  &nbsp;·&nbsp;
  <a href="https://discord.gg/VEkxEuUq8f">Discord</a>
  &nbsp;·&nbsp;
  <a href="https://vellbdo.com/fr/">Version française</a>
</p>

---

## Contents

- [Features](#features)
- [How it works](#how-it-works)
- [Installation](#installation)
- [Requirements](#requirements)
- [Privacy and safety](#privacy-and-safety)
- [FAQ](#faq)

## Features

Vell starts with the knowledge that raises your **maximum energy**, then helps you with the rest.

### 🔎 Sync your knowledge

- **Sync my knowledge…** opens a small panel over the game (or press **Ctrl + Shift + F11** in game).
- Open the game's Knowledge window and scroll through each category: Vell reads it on screen, one notch each time its light turns green.
- Every name read is checked against Vell's list of all knowledge entries: anything it does not recognise is left out, and the spelling always comes from the game.
- The panel lists the **categories still to open**, in the game's order, and flags in red any category you left before it was fully read.
- No need to read everything at once: each sync adds to the previous one, and **✓ Done** in game keeps your list up to date.

### 📖 The Directory

- Every knowledge entry of the game, sorted by category like in the game: what you have, what is left and the energy each category gives.
- Filters to get to the point: only what you are missing, categories that give energy, categories never read in game.
- Search by knowledge, category, NPC or place.
- Each knowledge entry has its own sheet: **how to get it** (who to talk to, which monster to defeat, which place to discover), where to go, and a small map of the spot.
- Adventure logs come with a step-by-step guide, from the quest to accept to the knowledge you earn.

### 🗺️ Plan my route

- Vell reads your position on the minimap and prepares a full trip **from where you stand**.
- The quickest knowledge comes first, so your energy rises fast, then the longer ones (quests, amity).
- Steps follow the game's roads, from place to place, without back-and-forth. A knowledge that requires another always comes after it.
- Your travel preferences are followed: everywhere, on land or at sea, your boat's home port, Magnus wells for long trips, amity knowledge and adventure logs.
- A hunting zone, or several knowledge entries from the same NPC, count as a single step.
- **Recalculate from my position** puts the next steps back in order from wherever you are.

### 🧭 Guided in game

- A small window over the game shows the current step, what to do, the direction and the distance left.
- It stays discreet on the road and grows as you get close.
- A line is drawn on your minimap: it starts in the direction you are walking and follows the roads and their forks.
- On arrival, Vell tells you what kind of place to look in when it matters: a cave, a crypt, a house, a roof, a bell tower…
- Adventure logs are split into small steps to tick, and the arrow and the line lead you to each one.
- **✓ Done** moves you on; **◀** takes you back one step.

### ⚑ Report in two clicks

- Over 99% of locations are confirmed. For the others, a red dot ● lets you know the information may be wrong.
- **⚑ Report** from a knowledge sheet, from the in-game window or from the sync panel: choose what is wrong (or *It's the right place, everything is correct*), then **Send**.
- Vell attaches what it knew at that moment (the knowledge, your position, the current step, a capture of the game) and the Vell team receives it privately.
- You follow the fix in a public thread on the Vell Discord, which only shows the knowledge and the problem. No Discord account is needed to send.
- No connection? The report leaves on its own the next time Vell starts.

## How it works

- **Screen reading only.** Vell takes images of the game window and reads them with the **text recognition built into Windows** (OCR). To find the game window, it only looks at the names of open programs.
- **On demand.** The Knowledge window is read only during a sync you start. While you follow a route, Vell reads only the minimap, about eight times per second, and nothing else.
- **Position.** Vell matches the minimap against its own world map to know where you are and which way you are going.
- **Routes.** Vell knows the roads of the game world and computes the shortest path between steps, then reorders them to avoid back-and-forth.
- **Updates.** Vell checks this page at launch and installs small updates by itself.

## Installation

1. Download **[Vell-Setup.exe](https://github.com/vellbdo/vell/releases/latest/download/Vell-Setup.exe)** and run it. No administrator rights needed.
2. If Windows shows *"Windows protected your PC"*: **More info**, then **Run anyway**. Vell is not digitally signed, which is common for a small project.
3. On first launch, choose Vell's language (English or French) and your game's language.
4. Sync your knowledge, then plan your first route.

Step-by-step installation with pictures, game settings and help: everything is on the [Vell Discord](https://discord.gg/VEkxEuUq8f).

## Requirements

| | |
|---|---|
| **Windows** | 10 or 11 (with the French language installed if your game is in French) |
| **Game** | In English or French, in windowed fullscreen or windowed mode |
| **UI scale** | 90 to 100% (80% minimum) |
| **Minimap** | 2D, fully zoomed out, at full opacity |

## Privacy and safety

- Vell never modifies the game, never reads its memory, and never uses your mouse or keyboard: it never plays for you.
- Its window shows over the game like any other Windows window.
- It never connects to your account or to the game servers.
- It only goes online for its updates and for your reports, when you click. No account, no ads, no statistics.
- Your knowledge, routes and settings stay on your PC, in the `%APPDATA%\Vell` folder. Uninstalling keeps this folder so you find your progress if you reinstall; delete it to erase everything.

## FAQ

**Is Vell free?**
Yes.

**Does it work with the English game client?**
Yes. Vell detects the game language at the first sync and uses the official names from the English game. Vell itself is available in English and French.

**The sync does not read anything.**
The sync panel tells you what is wrong. Most often: classic fullscreen, UI too small, Knowledge window closed or covered, or, with the game in French, the French language missing in Windows.

**Vell cannot find my position.**
Minimap in 2D, fully zoomed out and at full opacity, game UI between 90 and 100%, game in the foreground, then click **Plan my route** again. In a large area with no landmark, the search can take up to a minute.

**I did not get the update.**
Close and reopen Vell, or use **☰ › File › Check for updates…**. If nothing changes, reinstall Vell over it: your profile is kept.

**Another question?**
Ask it on the [Vell Discord](https://discord.gg/VEkxEuUq8f).

---

<sub>Independent community project, not affiliated with Pearl Abyss. Black Desert Online belongs to its respective owners.</sub>
