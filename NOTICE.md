# Credits and licences

## ROCKNIX

The Riivival card images (`Riivival-*-H700-DDR3.img.gz`, `Riivival-*-H700-DDR4.img.gz`) are the H700 image of
[ROCKNIX](https://github.com/ROCKNIX/distribution) 20261101, changed by Riivival. ROCKNIX is a fork of JELOS and
includes the work of CoreELEC, LibreELEC and many others. ROCKNIX doesn't endorse Riivival.

**What Riivival changed in the image:**
- EmulationStation (the program, its start script, resources, themes and translations) is removed;
- Riivival is added and starts in its place;
- the boot logo and boot text are replaced. The boot text says "based on ROCKNIX".

ROCKNIX's own configuration files and game launcher are kept.

**Licence of the images:** ROCKNIX's licence,
[Creative Commons BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). You may share and adapt them,
with credit, under the same licence, and not for commercial purposes. Riivival images are free and must never be
sold.

**Source code:** ROCKNIX's software is GPL v2. Its source is at
<https://github.com/ROCKNIX/distribution> (tag `20261101`). Software bundled in ROCKNIX keeps its own licence.

## Software bundled with Riivival

| Part | Licence | Source |
|---|---|---|
| snes9x2010 (SNES) | Snes9x licence, non-commercial | github.com/libretro/snes9x2010 @ 82904a95e9bab2c3e63395e4b9ece8fdca8b785d |
| Genesis Plus GX (Mega Drive, Master System, Game Gear) | Non-commercial | github.com/libretro/Genesis-Plus-GX @ 51348f65738b0c75f4b8b4488fbc67645e3769af, plus a Wii memory patch |
| FCEUmm (NES) | GPL v2 | github.com/libretro/libretro-fceumm @ fb919fb6fa881aaa6279b765d480220579e5c606 |
| Gambatte (Game Boy, Game Boy Color) | GPL v2 | github.com/libretro/gambatte-libretro @ b14881d382d251c75dcf465ccc9e0f1e1bb39ca9 |
| gpSP (Game Boy Advance) | GPL v2 | github.com/libretro/gpsp @ 5819380c2ffb0900219d700a382ee68c464ebb99 |
| Beetle PCE Fast (TurboGrafx-16 / PC Engine) | GPL v2 | github.com/libretro/beetle-pce-fast-libretro @ 4cf066e22533186d0cfad85a0fec2aced93e4e29 |
| BIZ UDPGothic font | SIL Open Font License 1.1 (`OFL.txt` ships with the font) | github.com/google/fonts (ofl/bizudpgothic) @ 6ce172f74aa355ea43eb964fa4a91570a4d3064d |
| stb_image | Public domain / MIT | github.com/nothings/stb |

## Nintendo

Riivival contains no Nintendo code, keys, BIOS files, fonts or artwork, and isn't affiliated with or endorsed by
Nintendo. "Wii", "Wii Remote", "Nunchuk" and "GameCube" are trademarks of Nintendo. Riivival is for consoles and
games you own.
