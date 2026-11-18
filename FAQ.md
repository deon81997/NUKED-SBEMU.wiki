<div align="center">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/title.gif" width="420" alt="NUKED SB-EMU">

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/icon-trophy.gif" alt="*"> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*"> <b><big>~*~ FAQ ~*~</big></b> <img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/star.gif" width="24" alt="*">

<i>You asked, we answered!!</i>

<img src="https://raw.githubusercontent.com/deon81997/NUKED-SBEMU/main/docs/90s/bar.gif" alt="----">

</div>


**Do I need a real Roland SC-55?**
No!! The SC-55 is emulated clock by clock (Nuked-SC55). You need your own ROM dumps from the module, or use a SoundFont, which needs none. If you *do* have a real synth, plug it into a USB MIDI cable ([[Synths]]).

**Are the ROMs included?**
No. Bring your own dumps; they go in `C:\SC55\ROMS` and are found by content.

**Will it run on my PC?**
Sound Blaster + FM + USB: any Pentium with a supported PCI sound chip ([[Sound Cards]]). The SC-55: a Pentium Pro / II at the very least, realistically ~1 GHz+ (mk1). Run Settings > Automatic setup for the real answer.

**Windows 98?**
Plain DOS for SBEMU: "Restart in MS-DOS mode". `SETUP98.BAT` adds the Windows side (`README98.TXT`):
- Sound Blaster (1.5 - 16), OPL3 and MPU-401 for DOS boxes (`SC55W.VXD`), played by the same synths
- a **"NUKED SB-EMU" MIDI device** for Windows programs
- a tray program with a settings window (Sound and MIDI, Joystick, Pad keys); settings shared with DOS; MIDI output switch (synth / USB) from the tray, Settings or `SC55W /MOUT:SYNTH|USB|USB2|NEXT`
- **joysticks**: any pad Windows knows plays DOS games in DOS boxes; *Set up...* adds a NUKED SB-EMU Game Port and Joystick for Windows games too
- **pad keys** per game in DOS boxes, and an unofficial Xbox 360 pad driver for Windows 98 (English install steps)
- **serial debug link** as in DOS: `SC55W /DBG:COM1[:level]` or Settings > Debug; `SC55W.VXD` writes COM1 itself, so the last lines reach `DBGLOG.PY` even when Windows hangs (lines marked W98)
- about 0.25% CPU while idle on a Pentium II; `SC55W.EXE` picks its SSE2 build (`SC55WM`) or the Pentium II one (`SC55W2`) itself
- command line: `C:\SC55\WIN98\SC55W.EXE` (start / status), `/SETTINGS`, `/EXIT`, `/VER`; `FILES\WIN98\SC55W.EXE /INSTALL` = SETUP98, `/UNINSTALL` removes it

**Protected-mode or real-mode game - which launcher?**
DOS/4GW-style games: `SC55.BAT`. Real-mode games: `SC55JEM.BAT` with JEMMEX loaded by CONFIG.SYS (or QEMM + `SC55QMM.BAT`). See [[Quick Start]].

**How do I stop SBEMU?**
You can't unload it: restart the PC.

**Does it change my CONFIG.SYS / AUTOEXEC.BAT?**
No. Only the optional `BOOTCFG.BAT` / `JEMMCFG.BAT` do, after a backup, and `C:\RESET.BAT` puts them back exactly.

**Which settings should my game use?**
Sound Blaster Pro (the default type; Sound Blaster 16 once SETTINGS has Type = SB16), port 220, IRQ 7, DMA 1 (16-bit 5 with SB16), General MIDI / MPU-401 at 330 - or whatever MENU shows top right.

**MT-32 games?**
`/VMT32:MT32` for that game (MENU > Games > SBEMU options) with your MT-32 dumps.

**Can I switch between the emulated synth and my real synth mid-game?**
Yes!! **Ctrl+Alt+F11**, or `SBEMU /MOUT:...` ([[Synths]]).

**My laptop has no gameport.**
SBEMU answers on port 201h with a USB pad ([[USB]]).

**CD music?**
Mount a .CUE + BIN in the CD images screen; it plays through your sound card ([[CD Images]]).

**Is it slow for the game?**
Every feature is measured on a Pentium II 450 before release; anything costing more than 1% is off by default or behind a switch.

**Something broke!!**
MENU > Files > Make a bug report, then open an issue with `BUGREP.TXT`. See [[Troubleshooting]].
