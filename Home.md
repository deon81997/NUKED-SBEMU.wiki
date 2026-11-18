<div align="center">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/title.gif" width="420" alt="NUKED SB-EMU">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/vox-port220.gif" alt="*"> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*"> <b><big>~*~ Welcome to the Wiki!!! ~*~</big></b> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*">

<i>A Roland Sound Canvas for your DOS games. No MIDI hardware needed!!</i>

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/bar.gif" alt="----">

</div>


<div align="center">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/port220-hello.gif" width="360" alt="Port 220 says hi"> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/vox-claude.gif" width="110" alt="Claude">

</div>

**NUKED SB-EMU** turns any PCI sound chip into a **Sound Blaster 16 + OPL3 + MPU-401** for plain DOS, and plays the
MIDI music through an emulated **Roland SC-55** (Nuked-SC55, your own ROM dumps), a **SoundFont**, an emulated
**MT-32 / CM-32L** or a **real synth on a USB MIDI cable**.
On top: a virtual CD drive with CD music, USB pads / keyboards / mice / sticks in DOS, a 3D menu and a MIDI player.

> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/new.gif" alt="*"> **AWE32 / AWE64 edition:** want a Sound Blaster AWE32 (EMU8000 wavetable at 620h) too? Get [NUKED-SBEMU-AWE](https://github.com/deon81997/NUKED-SBEMU-AWE).

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Newest version: beta.130-w98.10 <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/new.gif" alt="*">

<a href="https://github.com/deon81997/NUKED-SBEMU/releases/tag/v1.0.0-beta.130-w98.10-usb"><img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/btn-download.gif" alt="Download"></a> **[NUKED-SB-EMU-1.0.0-beta.130-w98.10-usb.zip](https://github.com/deon81997/NUKED-SBEMU/releases/tag/v1.0.0-beta.130-w98.10-usb)** (DOS pack + Windows 98 part). What changed: [[Changelog]].
`beta.130-w98.10` is DOS **beta.130** with the Windows 98 part caught up to it (tray "MIDI to", `SC55W /MOUT`, `/VER`, MPU-401 intelligent mode, SC-55 low-pass, pad key filters) and the serial debug link in Windows 98 (`SC55W /DBG:COM1`, free even when on).

**Which one??** [NUKED-SBEMU](https://github.com/deon81997/NUKED-SBEMU) = the main line (SC-55 / MT-32 / General MIDI pack) · [NUKED-SBEMU-AWE](https://github.com/deon81997/NUKED-SBEMU-AWE) = the AWE32 / AWE64 line (the same pack plus an emulated EMU8000 at 620h).

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Quick start!!

```text
  1. Unzip, copy NUKEDSB to the hard disk, run SETUP there (in DOS).
  2. Put your own SC-55 ROM dumps in C:\SC55\ROMS (or use a SoundFont).
  3. Restart in MS-DOS mode, run C:\SC55\MENU (Automatic setup), then C:\SC55\SC55.BAT.
  4. In the game's setup: Sound Blaster Pro (default; SB16 = Type 6 in SETTINGS) at 220 / IRQ 7 / DMA 1, General MIDI at 330.
  5. Windows 98 too? Run SETUP98.BAT and restart Windows.
```

Step by step: [[Quick Start]] (DOS) and [[Windows 98]].

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Start here!!

| | Page | What's on it |
|:---:|---|---|
| <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-crate.gif" width="32" alt="*"> | [[Quick Start]] | install, first boot, SC55 / SC55JEM / HYBRID |
| <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-win98.gif" width="32" alt="*"> | [[Windows 98]] | DOS boxes, the "NUKED SB-EMU" MIDI device, tray "MIDI to", /VER |
| <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-speaker.gif" width="32" alt="*"> | [[Sound Cards]] | every PCI chip SBEMU drives, Audigy S/PDIF |
| <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-sc55.gif" width="32" alt="*"> | [[Synths]] | SC-55, MT-32, SoundFonts, USB MIDI, /MOUT switching |
| <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-gamepad.gif" width="32" alt="*"> | [[USB]] | pads, keyboard, mouse, sticks, controllers |
| <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-disc.gif" width="32" alt="*"> | [[CD Images]] | uCDD, .ISO / .CUE / .MDM, CD music |
| <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-menu.gif" width="32" alt="*"> | [[MENU and Settings]] | the menu, 3D menu, SETTINGS |
| <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-note.gif" width="32" alt="*"> | [[MIDPLAY]] | the MIDI player |
| <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-bug.gif" width="32" alt="*"> | [[Tools]] | SBDIAG, GAMETEST, JOYTEST, USBTEST, WCSET, BUGREP, P5TEST |
| <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-scroll.gif" width="32" alt="*"> | [[Switch Reference]] | every SBEMU option in one table |
| <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-book.gif" width="32" alt="*"> | [[Troubleshooting]] | fixes by symptom |
| <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-laptop.gif" width="32" alt="*"> | [[Tested Hardware]] | the real PCs every build runs on |
| <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-trophy.gif" width="32" alt="*"> | [[FAQ]] | quick answers |
| <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-scroll.gif" width="32" alt="*"> | [[Changelog]] | every release, one line each |
| <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-claude.gif" width="32" alt="*"> | [[Credits]] | who made what |

## <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="22" alt="*"> Get it!!

<a href="https://github.com/deon81997/NUKED-SBEMU/releases"><img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/btn-download.gif" alt="Download"></a>
The newest zip is always on the [Releases page](https://github.com/deon81997/NUKED-SBEMU/releases). The pack's `README.TXT` is the full manual; this wiki is the friendly tour.

<div align="center"><img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/construction.gif" width="220" alt="Under construction"><br><sub>this wiki is ALWAYS under construction... please come back soon!! :-)</sub></div>
