# Getting started

From download to a live overlay in about five minutes. No code, no terminal.

## 1. Download

Get the latest version from the [Releases page](https://github.com/manucruzleiva/obs-tcg-overlay/releases):

- **`OTO-Setup-x.y.z.exe`**: installs OTO for your user and keeps itself up to date. **Recommended.**
- **`OTO-x.y.z-portable.exe`**: runs from any folder or a USB stick without installing. It does not update itself and the first start can take up to a minute.

## 2. Run it

An icon appears in the system tray (near the clock) and the control panel opens.

- Windows may show a blue **"Windows protected your PC"** screen the first time. Click **More info, then Run anyway** ([why](https://github.com/manucruzleiva/obs-tcg-overlay/blob/main/docs/SIGNING.md)).
- If Windows Firewall asks, choose **Private networks**, so a phone or tablet on your network can reach OTO.

## 3. Add the overlay to OBS

Under *Sources* click **+**, choose **Browser**, and set:

| Setting | Value |
|---------|-------|
| URL | `http://localhost:6767/overlay` |
| Width / Height | `1920` / `1080` |
| Shutdown source when not visible | **off**, so the overlay keeps its state when you change scenes |
| Control audio via OBS | **on**, only if you want [sound effects](https://github.com/manucruzleiva/obs-tcg-overlay/blob/main/docs/USING.md#sound-effects) on their own track |

If OBS runs on a different computer than OTO, use OTO's network address instead of `localhost` (see [Producing together](Producing-Together)).

## 4. Play

In the control panel, type the trainers' names and start. Press **`?`** to see every keyboard shortcut ([the list](Keyboard-Shortcuts)).

<p align="center">
  <img src="https://raw.githubusercontent.com/manucruzleiva/obs-tcg-overlay/main/assets/screenshots/control-panel.png" alt="The control panel" width="820">
</p>

## Good first things to try

- **`A`** deploys an Active Pokémon (search a card), **`B`** edits the bench.
- **`↓`** takes a prize card for the player whose turn it is. The game is won by itself when the last prize card is taken, and the producer can undo it.
- **`K`** knocks out one Pokémon or several, with the prizes each is worth.
- **`Ctrl` + `Z`** undoes anything.
- Open **Settings** to hide or show any piece of the overlay, switch on sounds, or try a different look.

## How it works

OTO runs on one computer, usually the streaming PC, and offers two web pages: the **control panel** where producers click, and the **overlay**, a transparent graphic that OBS shows. What happens in the control panel appears on the overlay at once. Nothing is uploaded: it stays on your own network.
