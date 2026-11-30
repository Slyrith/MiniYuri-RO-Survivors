<div align="center">

# 🌸 MiniYuri — RO Survivors

**Free • Unofficial • Community-Driven Browser Extension**

A free browser-side gameplay customization and automation tool for **RO Survivors**, with combat modifiers, character attributes, customizable Auto Run, and a compact in-game menu.

**Latest version: v1.0.5**

[Download Latest Release](https://github.com/Slyrith/MiniYuri-RO-Survivors/releases) · [Join Our Discord](https://discord.gg/DvP8UxQP3J)

</div>

---

## ✨ Features

### ⚔️ Gameplay & Combat Customization

- **God Mode** — Attempts to prevent ordinary damage handled by the game client.
- **Combat Modifiers** — Outgoing damage, critical chance and damage, attack area, extra projectiles, haste, movement, damage reduction, regeneration, and more.
- **Utility Effects** — Discovery, Double Cast, in-match EXP/Zeny modifiers, and Game Speed where supported.
- **Attribute Modifiers** — STR, AGI, VIT, INT, DEX, and LUK with editable values and reset controls.
- **Session Controls** — Optional settings persistence, individual resets, and a reset-all option.

The game may enforce its own mechanics or server checks. Client-side values are not guaranteed to produce permanent account changes.

### 🔄 Automatic Dungeon & Event Runs

- Select a supported dungeon or seasonal event and repeat it automatically.
- Start the chosen stage through the game's normal interface.
- Handle difficulty confirmation, card selection, Deity selection, and completed-run results.
- Automatically recognize **To be continued** and **Your last run** notices when enabled.
- Optionally use the game's **End run** button after the last boss when the normal loot phase begins.
- Recover from certain interrupted inputs, with a manual Resume control.
- Configure run count, between-run delay, interaction pace, and emergency stop.
- Optional one-time recovery reload if a recognized last-run notice leaves the page stuck.

**Supported map availability depends on your progression, current game version, and the game's native unlock requirements.** MiniYuri cannot guarantee entry to locked maps.

### 🧠 Smart Auto Skills & Auto Chests

MiniYuri offers three independent selection modes for skills and treasure chests.

| Mode | Description |
|---|---|
| **MiniYuri Smart** | Selects offered cards using five customizable priority filters. |
| **Game Auto** | Activates RO Survivors' original Auto Skills / Auto Chests functionality. |
| **Manual** | Leaves card selection to the player. |

**Smart selection features:**

- Five customizable skill priorities.
- Five customizable chest priorities.
- Prioritize new attacking skills when filling skill slots.
- Prefer empty chest slots before replacements.
- Configurable fallback behavior.
- Support for chest replacement confirmations.
- Choice history for reviewing selections.

Game Auto uses the game's native selection behavior and does not follow MiniYuri's custom filters.

### 🗺️ Dungeons & Seasonal Events

MiniYuri supports automatic runs across compatible expeditions, including:

- Prontera Fields and other existing expeditions.
- Geffen Fields.
- Goblin Camp.
- Goblin Throne.
- Supported seasonal events, including Lantern Festival.

Stage selection identifies the rendered stage label or level range rather than relying only on fixed list positions.

Available stages and events depend on the current RO Survivors version.

### 🎨 Interface & Customization

- Draggable and minimizable interface.
- Quick-access Combat, Attributes, and Auto Run menus.
- Custom modifier values and reset controls.
- Optional settings persistence.
- Configurable Auto Run preferences.
- Automatic recovery from certain interrupted interactions.
- Game connection status indicator.
- Discord community shortcut.

**Keyboard shortcuts:**

- `Alt + G` — Toggle God Mode.
- `Alt + Shift + R` — Emergency stop for Auto Run.

### 🌐 Language Support

MiniYuri currently supports:

- **English**
- **Traditional Chinese (繁體中文)**
- **Simplified Chinese (简体中文)**

Change languages through **Settings → Menu Language**.

---

## 📦 Download

Download the latest version from the:

**[MiniYuri GitHub Releases Page](https://github.com/Slyrith/MiniYuri-RO-Survivors/releases)**

| Format | Supported browsers |
|---|---|
| Browser Extension (`.zip`) | Chrome, Edge, and compatible Chromium browsers |

MiniYuri is distributed as a browser extension.

---

## 🧩 Installation

1. Download the latest extension ZIP from [GitHub Releases](https://github.com/Slyrith/MiniYuri-RO-Survivors/releases).
2. Extract the ZIP into a permanent folder.
3. Open `chrome://extensions` or `edge://extensions`.
4. Enable **Developer Mode**.
5. Click **Load unpacked**.
6. Select the extracted folder containing `manifest.json`.
7. Open or refresh [RO Survivors](https://ro-survivors.com/).

**Important:** Disable or remove older MiniYuri extensions before installing a new version.

---

## 🎮 How to Use

### Gameplay Modifiers

1. Open RO Survivors and start a run.
2. Open MiniYuri.
3. Enable God Mode or select Combat / Attributes.
4. Customize the available settings.
5. Reset modified values when needed.

The connection indicator reports locally observed game state. It does not guarantee immunity from every death condition or server acceptance of modified values.

### Auto Run

1. Open the game's Expedition Stages menu or supported event-host screen.
2. Open **MiniYuri → Auto Run**.
3. Select your preferred dungeon or event.
4. Configure the number of runs and interaction delays.
5. Choose your Auto Skills and Auto Chests modes.
6. Set priority filters if using MiniYuri Smart.
7. Press **Start Auto Run**.

MiniYuri will attempt to complete supported selection screens and repeat the selected activity.

Automation uses synthetic browser inputs and may pause if an unexpected game screen appears.

**Emergency Stop:** `Alt + Shift + R`

---

## 🔄 Updates & Compatibility

MiniYuri is developed alongside RO Survivors updates.

Game updates may introduce new stages, abilities, interface layouts, or internal changes that affect compatibility.

New MiniYuri releases may include:

- New gameplay features.
- Additional dungeon and event support.
- Improvements to existing modifiers.
- Auto Run enhancements.
- Bug fixes and reliability improvements.
- Additional interface translations.

For version-specific changes, visit [GitHub Releases](https://github.com/Slyrith/MiniYuri-RO-Survivors/releases).

Community announcements are also posted on [Discord](https://discord.gg/DvP8UxQP3J).

---

## 🛠️ Support & Bug Reports

Found a problem or have a feature suggestion?

Join the [Yuri Discord Community](https://discord.gg/DvP8UxQP3J) to report bugs, share feedback, and discuss MiniYuri.

Please include:

- MiniYuri version.
- Browser and browser version.
- Game version, if known.
- Steps to reproduce.
- Expected and actual behavior.
- Relevant screenshots or error messages.

Please do not share passwords, authentication tokens, cookies, or other private account information.

---

## 💗 Our Philosophy

**MiniYuri is free and community-driven.**

Our goal is to create accessible tools, experiment with gameplay mechanics, and improve the project through community feedback.

MiniYuri is distributed without paid feature subscriptions or paywalls.

Suggestions, feedback, and bug reports are always welcome.

---

## ⚠️ Disclaimer

MiniYuri — RO Survivors is an **unofficial, fan-made project**.

It is not developed, approved, affiliated with, or endorsed by RO Survivors or its developers.

MiniYuri includes client-side gameplay modifications and automation. Their use may violate the game's rules and could result in account restrictions or other penalties.

Features are provided as-is, without guarantees of functionality, compatibility, safety, or continued operation.

RO Survivors and its associated assets belong to their respective owners. MiniYuri branding and mascot are separate from the game.

---

<div align="center">

### 🌸 Made for the Yuri Community

**Free Tools. Community Development. Continuous Improvement.**

[GitHub Releases](https://github.com/Slyrith/MiniYuri-RO-Survivors/releases) · [Discord Community](https://discord.gg/DvP8UxQP3J)

</div>
