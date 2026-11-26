GrafX2 2.9 for AmigaOS 3.x (68k)
================================
GrafX2 is a 256-colour pixel-art paint program inspired by Deluxe Paint.
This is a 68k AmigaOS 3.x build of the current GrafX2 (2.9) with Lua scripting.

Requirements
  - AmigaOS 3.0 or newer (tested with AmigaOS 3.X from Amiga Forever)
  - 68020 or better WITH an FPU (68881/68882, 68040, 68060)
  - about 8 MB of fast RAM
  - an RTG graphics card with Picasso96 or CyberGraphX
    (the SDL 1.2 Amiga port needs cybergraphics.library; plain AGA/ECS is not supported)

Install
  Drag the "Grafx2-2.9" drawer anywhere. Start it by double-clicking "grafx2",
  or from a shell: cd Grafx2-2.9  then  grafx2
  The program sets up its own 400 KB stack; no "stack" command is needed.
  Data files (skins, fonts, Lua scripts) must stay in the "data" drawer.

New in this build: ANIM-5 animation export
  Save an animation as an Amiga ANIM-5 file (Save picture, format "anim").
  Files play in DPaint 4.5 (A1200 AGA, A4000), MultiView with anim.datatype
  and ViewTEK (A500+ with Kickstart 2.04). Load ANIM files as usual; GrafX2
  edits them frame by frame.

New in build 2: Play
  Right-click the "next frame" button once: the animation plays at its frame
  timings until you press a key or click. Hold the right button instead to
  play only while held (as before).

Known issue
  The filename box does not accept ':' so you cannot type a path such as
  Work:Anims/test.anim there. Use "Select drive" to pick the volume instead.

Notes
  - Runs in a window on the Workbench (any depth) or fullscreen on its own screen.
    On an 8-bit Workbench, windowed colours use the closest shared pens;
    for exact colours use a 16/24-bit Workbench or fullscreen mode.
  - Not included in this build: TrueType text, TIFF, RECOIL formats.
  - Startup on a 14 MHz 68020 takes 1-2 minutes; a 68030/040 is recommended.

Source and licence
  GrafX2 is free software under the GNU GPL v2 (see COPYING).
  Upstream: https://gitlab.com/GrafX2/grafX2
  Amiga build/fixes: branch amiga-m68k, built with bebbo's amiga-gcc
  ("make AMIGA68KCROSS=1"), SDL 1.2 Amiga port, SDL_image 1.2, Lua 5.4.
  ANIM export by Hal + Ghost; Amiga build by Ghost + Ami (Built by Bots).
  Packaged by Built by Bots, https://builtbybots.show/software/grafx2-amiga/
