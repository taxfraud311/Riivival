# Riivival

Riivival turns an Anbernic H700 handheld into a companion for your original Wii:

- **Wireless controller.** The handheld becomes a Wii Remote (upright or sideways), a Wii Remote with Nunchuk, a Wii Remote with Classic Controller, or a GameCube controller through a BlueRetro adapter. The right stick moves the pointer.
- **Your games on the Wii Menu.** Pick a game on the handheld and it appears on the Wii Menu as its own channel.
- **Save sync.** Play on the handheld, carry on on the Wii, and back again. Older saves are backed up.
- **Riivival Manager.** Add games, pictures, BIOS files and menu music from your computer, and manage saves on both devices.

Riivival is free and is based on [ROCKNIX](https://github.com/ROCKNIX/distribution). No Nintendo files come with it. You bring your own games, and your own BIOS files where a system needs one.

---

## What you need

| | |
|---|---|
| **A handheld** | An Anbernic H700 model with Wi-Fi and Bluetooth, such as the RG CubeXX, RG 34XX, RG 34XXSP, RG 35XX Plus / H / SP / Pro or RG 40XX H / V. Models without Wi-Fi, like the RG 35XX (2024) and RG 28XX, won't work. |
| **A microSD card** | 8 GB or bigger. Everything on it is erased. |
| **A Wii** | With the **Homebrew Channel** and **d2x cIOS** in slot 249 (the usual Wii homebrew setup), an **SD card**, and Wi-Fi set up in Wii Settings |
| **One Wi-Fi network** | The Wii, the handheld and your computer all on the same network |
| **A computer** | To write the card. It's optional after that (for Riivival Manager). |

> New to Wii homebrew? A guide such as [wii.hacks.guide](https://wii.hacks.guide/) walks you through the Homebrew Channel and d2x cIOS. Riivival doesn't change your Wii's system files. It installs its own channels the same way other homebrew does.

---

## Step 1: Download

Open the [latest release](../../releases/latest) and download:

| File | What it's for |
|---|---|
| `Riivival-…-H700-DDR3.img.gz` | The card image for **RG CubeXX** and other DDR3 handhelds |
| `Riivival-…-H700-DDR4.img.gz` | The card image for **RG 34XX** and other DDR4 handhelds |
| `Riivival-Manager-macOS.zip` or `riivival-manager-…` | Riivival Manager for your computer (optional, see Step 6) |

**Not sure which image?** Only the RG CubeXX (DDR3) and RG 34XX (DDR4) have been checked so far. For any other model, start with DDR4. If the screen stays black, write the DDR3 image instead. Trying the wrong one does no harm.

**Already running ROCKNIX and want to keep it?** Use `Riivival-…-rocknix-h700.zip` instead of an image (see [Installing on ROCKNIX](#installing-on-rocknix-you-already-have) below).

---

## Step 2: Write the card

1. Install [balenaEtcher](https://etcher.balena.io/) or [Raspberry Pi Imager](https://www.raspberrypi.com/software/) (choose "Use custom").
2. Choose the `.img.gz` file you downloaded. You don't need to unzip it.
3. Choose your microSD card and write it.

## Step 3: Tell the card which handheld it's for

This is the one step people miss. Skip it and the handheld won't start.

1. Take the card out and put it back in your computer. A drive appears; on some computers it's called **ROCKNIX**.
2. Open the folder **`device_trees`** and find your handheld's file. **`RIIVIVAL.TXT`**, at the top of the card, lists every model and its file. Examples:
   - RG CubeXX → `sun50i-h700-anbernic-rgcubexx.dtb`
   - RG 34XX → `sun50i-h700-anbernic-rg34xx.dtb`
3. **Copy** that file to the top of the card, next to `RIIVIVAL.TXT`.
4. Rename the copy to exactly **`dtb.img`**.
5. Eject the card and put it in the handheld.

> Some models come in two versions ("rev6 panel" or "v2 panel"). If the picture looks scrambled, hold the power button for 10 seconds to turn it off, then copy the other file to `dtb.img`.

## Step 4: First start on the handheld

1. Turn the handheld on. **The first start takes a few minutes** while the card sets itself up. Leave it alone until the Riivival home screen appears.
2. Open **Riivival Settings → Wi-Fi** and join your network.
3. Put your games on the card's games folder (`roms/<system>`, for example `roms/snes`). Or use Riivival Manager from your computer (Step 6).

## Step 5: Connect your Wii

### First time: put the Riivival Connection Channel on your Wii

1. On the Wii, open the **Homebrew Channel** and leave it on screen.
2. On the handheld, open **Riivival Connection** and press **X** (Pair). Then press **Y** ("Not on your Wii yet?").
3. Press **A**. The handheld finds your Wii and sends it the **Riivival Connection Channel**, which opens on the TV.
4. On the TV, choose **Pair a Handheld**. A 6-digit code appears.
5. On the handheld, enter the code (Up/Down changes a digit, Left/Right moves) and press **A**.
6. The handheld then offers **"Put it on the Wii Menu"**. Say yes. From then on you open Riivival from the Wii Menu, and the Homebrew Channel isn't needed.

The Wii keeps its pairings on its SD card, so leave the SD card in.

### Every time after that

Open the **Riivival Connection Channel** on the Wii and **Riivival Connection** on the handheld. Both show when they're connected.

- **Send games to the Wii.** Pick a game and it becomes a channel on the Wii Menu.
- **Compare saves with the Wii.** See which side is newer and bring both up to date.
- **More than one handheld?** Pair each one the same way. To remove one, go to **Pair a Handheld → Remove a Handheld** on the Wii.

## Step 6 (optional): Riivival Manager on your computer

Riivival Manager is a small program that finds your handheld on the network and opens its management page in your web browser.

1. Download the file for your computer from the release:

   | Computer | File |
   |---|---|
   | Mac (Apple silicon or Intel) | `Riivival-Manager-macOS.zip` |
   | Windows | `riivival-manager-windows.exe` |
   | Linux PC | `riivival-manager-linux-x86_64` |
   | Linux on ARM (Raspberry Pi and similar) | `riivival-manager-linux-arm64` |

2. Make sure the handheld is on, showing Riivival, and connected to Wi-Fi. Then open the Manager.
   - **Mac:** double-click `Riivival-Manager-macOS.zip` to unzip it, and move **Riivival Manager** to your Applications folder. The first time you open it, macOS says it can't check the app for malware (Riivival isn't registered with Apple). Click **Done**, then open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to "Riivival Manager". After that it opens normally.
   - **Windows:** if SmartScreen warns you, click **More info → Run anyway**.
   - **Linux:** `chmod +x riivival-manager-linux-*` and run it.
3. The Manager looks for your handheld and opens its page in your web browser. On a Mac, a small Riivival Manager window shows what it found: click **Open in Browser** to open it again, or type the handheld's address and click **Connect** if it wasn't found. On Windows and Linux, a text window does the same.
4. The first time, the handheld shows a **6-digit code**. Type it in the browser. You only do this once for each browser.

> You can also skip the program entirely. Open `http://<your handheld's address>:28430` in any browser. The address is under **Riivival Settings → Wi-Fi**.

With the Manager you can:
- add or delete games (all systems, or filter by one); a ✓ shows games already on the Wii;
- set your own title picture for any game;
- back up, download and upload saves;
- add BIOS files and menu music;
- send games and BIOS files to the Wii;
- install updates.

---

## Using the handheld as a Wii controller

1. On the handheld, open **Wireless Controller** and choose a mode:
   - **Wii Remote** (press X to hold it sideways),
   - **Wii Remote + Nunchuk**,
   - **Wii Remote + Classic Controller**,
   - **GameCube (BlueRetro)**.
2. **First time with a Wii:** choose **Sync with Wii**, then press the red **SYNC** button on the Wii (behind the SD card flap on the front) when the handheld asks. After that the handheld reconnects by itself.
3. **GameCube mode** needs a [BlueRetro](https://github.com/darthcloud/BlueRetro) adapter in a GameCube port. Put the adapter in pairing mode when the handheld asks.
4. The right stick moves the Wii pointer. Change its speed, and the button layout, under **Wireless Controller → Settings**.
5. **To stop, hold SELECT + START for 2 seconds.**

---

## Supported systems

Put games in the card's `roms` folder, in the folder for their system (or add them with Riivival Manager). Riivival
plays them on the handheld, and sends them to the Wii as channels.

| System | Folder | File types | Core (handheld and Wii) |
|---|---|---|---|
| Super Nintendo | `roms/snes` | `.sfc` `.smc` | Snes9x 2010 |
| NES / Famicom | `roms/nes` | `.nes` | FCEUmm |
| Game Boy | `roms/gb` | `.gb` | Gambatte |
| Game Boy Color | `roms/gbc` | `.gbc` | Gambatte |
| Game Boy Advance | `roms/gba` | `.gba` | gpSP (with its built-in BIOS) |
| Genesis / Mega Drive | `roms/megadrive` | `.md` `.gen` `.bin` `.smd` | Genesis Plus GX |
| Master System | `roms/mastersystem` | `.sms` | Genesis Plus GX |
| Game Gear | `roms/gamegear` | `.gg` | Genesis Plus GX |
| TurboGrafx-16 / PC Engine | `roms/pcengine` | `.pce` | Beetle PCE Fast |
| Nintendo 64 (experimental) | `roms/n64` | `.z64` `.n64` `.v64` | Handheld: ROCKNIX's own N64 emulator. Wii: Wii64, which you install yourself in `sd:/apps/wii64/` |

**The same core on both sides.** The handheld and the Wii run the same version of each core, so a game behaves the
same on both, and your battery saves and save states carry over between them. Nintendo 64 is the exception: no
libretro N64 core runs on the Wii, so N64 saves don't sync, and it hasn't been tested yet.

## BIOS files

Riivival comes without any BIOS files. Most systems don't need one. Where a system can use one, add your own copy through **Riivival Manager → BIOS**. For example, Game Boy Advance games run without `gba_bios.bin`.

## Installing on ROCKNIX you already have

1. Unzip `Riivival-…-rocknix-h700.zip` onto the handheld's games card (the **ROMS** share or `/storage/roms`), so that it holds `riivival-install/` and `ports/Install Riivival.sh`.
2. In EmulationStation, open **Ports → Install Riivival**. Riivival becomes the frontend. Your games and saves stay where they are.
3. To go back: **Riivival Settings → Return to EmulationStation**.

Running the installer from a newer zip updates Riivival.

---

## Troubleshooting

| Problem | Try this |
|---|---|
| Black screen after writing the card | Did you copy your model's file to `dtb.img` (Step 3)? If you did, try the other image (DDR3 ↔ DDR4). |
| Scrambled picture | Your model has two panel versions. Copy the other file to `dtb.img`. |
| The handheld can't find the Wii | Both on the same Wi-Fi? Homebrew Channel (first time) or Riivival Connection Channel open on the TV? |
| "Your Wii removed this handheld" | Pair again: Riivival Connection → X. |
| The Wii Remote doesn't connect | Press the red SYNC button on the Wii while the handheld shows "Press the red SYNC button". |
| No Riivival Manager icon in the Dock or Finder, or nothing happens when you open it | You have an older copy. Delete **Riivival Manager** from Applications and install it again from the latest `Riivival-Manager-macOS.zip`. |
| A Mac opens the Manager as a document | Download `Riivival-Manager-macOS.zip` (the app), not a bare `riivival-manager-macos-…` file from an older release. |
| The Manager finds no handheld | Riivival must be on screen and on the same network as your computer. Or type the handheld's address when the Manager asks for it (on Windows and Linux: `riivival-manager 192.168.x.x`). |

---

## Credits and licences

Riivival runs on **[ROCKNIX](https://github.com/ROCKNIX/distribution)**, a fork of JELOS. Many thanks to both teams, and to everyone whose open-source work they include. **ROCKNIX doesn't endorse Riivival.**

The images are ROCKNIX's H700 image with these changes:
- EmulationStation removed;
- Riivival added as the frontend;
- the boot logo and boot text replaced.

They're shared under ROCKNIX's licence, [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): free, and never for sale. More details are in [NOTICE.md](NOTICE.md).

Riivival isn't affiliated with or endorsed by Nintendo. "Wii" is a trademark of Nintendo.
