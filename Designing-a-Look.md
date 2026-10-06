# Designing a look

A **design** gives the overlay its own identity: a store, a league, an event, a streamer. It is shared as a single **`.oto`** file (really a zip): drop it on the control panel or double-click it to install it.

<p align="center">
  <img src="https://raw.githubusercontent.com/manucruzleiva/obs-tcg-overlay/main/assets/screenshots/overlay-design.png" alt="The overlay wearing a design" width="720">
</p>

## What a design can change

| Part | What you control |
|------|------------------|
| **Colors** | Panels, text, highlight, trainer colors, the color of each kind of card (abilities, Pokémon Tools, the Stadium, Supporters), status colors, borders, shadows, corner roundness, animation speed |
| **Pictures** | Logo, background, trainer avatars, prize card back, card back, strips of energy and status icons, and a frame for each reserved space |
| **Fonts** | A main font, plus a font for names, numbers, labels, announcement titles, subtitles and small text |
| **Layout** | The position and size of every piece, on a wide or a tall screen |
| **Reserved spaces** | Up to six places kept clear for a camera feed (rectangle, rounded or oval), with your own frame over each |
| **Cards** | Which part of a card shows for the Active Pokémon, the bench, the Stadium, the prize cards and the Pokémon Tools |
| **Prize cards** | The back (English, Japanese, a Poké Ball or your own) and the layout |
| **Sounds** | A sound for any moment of a match |

Everything is optional: what a design leaves out is the built-in look. A design can never point at a web address, so it works offline.

## Your first design in ten minutes

1. Open the control panel, **Settings, Look**.
2. Click **New**, give it a name (`Store League`) and **Create**. (Or start from **Copy of the built-in look**.)
3. Change a few **colors**: *Highlight*, *Trainer A color*, *Trainer B color*. Leave a color empty to keep the built-in one.
4. Upload a **Logo** and a **Background** under *Pictures and font*.
5. Click **Put on the overlay**. If OBS is showing the overlay, you see it right away; changes save by themselves.
6. Click **Layout and crop** to open the editor, move and resize the pieces where you want them (a canvas with a grid and snapping lines), and close it.
7. **Save as .oto** to share it.

The built-in look is also included in the repository as a `design.json` file to start from and learn how a design is written.

## Guides

- [Design guide](https://github.com/manucruzleiva/obs-tcg-overlay/blob/main/docs/DESIGNING.md): from a first color change to a full custom screen
- [The `.oto` file format](https://github.com/manucruzleiva/obs-tcg-overlay/blob/main/docs/PACKAGE-FORMAT.md): every field, if you want to make one by hand
- [The built-in look as a design file](https://github.com/manucruzleiva/obs-tcg-overlay/tree/main/docs/examples/built-in-look)
