# Gock mascots

The mascot catalog for [Gock](https://github.com/gock-app/gock): animated characters that live in a dock and react to what happens on the computer, such as a low battery, a finished download or music playing.

Each mascot is a folder of SVG animations plus a `motion.json` that says which animation plays when. Gock downloads them from this repository's `main` branch, so a mascot merged here shows up in the app's catalog.

## Mascots

| Mascot | Mascot | Mascot | Mascot |
|---|---|---|---|
| Gock | Bitto | Lippy | Lag |
| Beaty | Blinky | Brainy | Handy |
| Hearny | Sniffy | PurpleBear | Pingo |
| Trashy | Tubo | Pixoo | Floppy |
| The Mask | | | |

`catalog.json` lists them with their versions. A mascot's version is also in its own `motion.json`; keep the two the same.

## Layout

```text
catalog.json            the list Gock reads
mascots/
└── <id>/
    ├── motion.json     the animations and when each one plays
    ├── phrases/        what the mascot says, one file per language
    └── front/          a pose: base/ (still, idle, talk) and reactions/
```

The format is described in full in [Making a mascot](https://github.com/gock-app/gock/blob/main/docs/MASCOTS.md): the folder, `motion.json`, the occasions an animation can be tied to, and the phrases. The mascots here need a Gock that reads `animations` in `motion.json`; older versions refuse them.

## Trying a mascot locally

Clone this repository and point Gock at it. It then reads your copy instead of the online one:

```powershell
git clone https://github.com/gock-app/mascots.git
$env:GOCK_MASCOT_CATALOG_DIR = "C:\path\to\mascots"
```

The path is absolute and holds `catalog.json` and `mascots/<id>/`. To try a single folder without the catalog, use **Import folder…** in **Preferences → Mascots**.

## Adding or changing a mascot

1. Put the folder in `mascots/<id>/`, with the `id` in lowercase letters, digits and `-`.
2. Add it to `catalog.json`, or raise its `version` there and in its `motion.json` when you change one that exists.
3. Keep each animation a single self-contained SVG, with the motion written inside the file (`animate`, `animateTransform`) rather than in scripts or linked images.

## License

The mascots, their drawings and animations are licensed under [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0). You may use, adapt and redistribute them, including commercially, as long as you give credit, link to the license and say if you made changes.

A suitable credit is: *Gock mascots, https://github.com/gock-app/mascots, CC BY 4.0*.

The Mask is fan art of a character that belongs to others, so this license does not cover it; see its [CREDITS.md](mascots/themask/CREDITS.md).
