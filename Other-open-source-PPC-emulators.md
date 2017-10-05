May be useful for reference with further development. Of course, a lot of these are other chips based on the PPC architecture that have nothing to do with Macs, and indeed might have other structural differences that would make them unsuitable for Mac emulation, but eh, could be useful. Besides, listing things is fun. It allows me to ignore the existential dread.

As we may already know, SheepShaver right now emulates a PowerPC G4 @ 100MHz, with JIT and interpreter modes. That's what it tells the emulated system its CPU is,anyway. Now let's look at the others.

[QEMU](https://www.qemu.org/): Apple Beige Power Mac G3, Sawtooth Power Mac G4
- GPL2 (Tiny Code Generator is BSD)
- Probably the only real SheepShaver alternative out there right now
- Only does 9.04 to 9.2 (and Mac OS X, but who cares about newfangled OSes right?)
- I could never get it working myself, maybe because I'm too stubborn to install OS 9 again and tried to use my SheepShaver disk images, maybe because it's command line and complex and that's just how QEMU is
- Apparently has problems with audio
- If I'm reading the documentation correctly, networking only works under OS X
- Uses OpenBIOS to emulate Open Firmware
- Emulates ADB keyboard/mouse, something called a "UniNorth" or "Grackle" PCI bridge, generic VGA card with Bochs extensions (does it have 3D? Can I finally play Bugdom?), NE2000 network card

[Dolphin](https://dolphin-emu.org/): Gekko used in Nintendo Gamecube / Triforce arcade machines, Broadway used in Nintendo Wii
- GPL2+
- Interpreter, cached interpreter, and JIT modes
- Emulation is actually quite far along, and it's actively developed by a lot of people, fuck I love Dolphin so much
- Gekko is based on the same PPC 750CXE that some iBook models and the last iMac G3 used, but with 50 new instructions, a modified FPU with SIMD (I hope it's still backwards compatible with the old FPU instructions), and runs at 486MHz as opposed to the 750CXE's 100-133MHz, 256KB L2 cache, 162MHz memory bus.
  - A number of Macs used the 750CX which the 750CXE is a minor revision of (increased speed to 700MHz and 133MHz memory bus, which Gekko increases further anyway)
- Broadway uses the G3 microarchitecture and is actually nearly identical to a PowerPC 750CL; Power Mac G3s used the PPC 750 without the CL but still. Runs at 726MHz
- Emulates Gamecube MMU

[MAME](http://mamedev.org/): Power Mac 6100
- GPL2, but Mac emulation is BSD licensed
- pmac6100 driver (in mac.cpp) doesn't work, in particular sound doesn't work (MACHINE_NOT_WORKING | MACHINE_NO_SOUND)
- welp
- The PowerPC device is there, though, and I can't tell if it works or not
- macpci.cpp is also a Mac-related thing for PCI Macs, but it is currently only there for the Bandai Pippin

---
Power Architecture but not necessarily a microarchitecture that would be of any use:

[Decaf](https://github.com/decaf-emu/decaf-emu): Espresso used in Nintendo Wii U
- GPL3
- Advertises compatibility with explicitly nothing (Github issues provide a bit more insight into how far along the emulation actually is)
- JIT and interpreter
- Espresso MIGHT be G3 microarchitecture actually, but who knows yet

[Xenia](http://xenia.jp/): Microsoft XCPU/Xenon used in Xbox 360
- In "early development" so it might not be all there yet
- Seems to use JIT from what I can tell
- BSD license

[RPCS3](https://rpcs3.net/): Cell used in Sony PS3 (but also some other applications, like some PCI-E cards for transcoding video)
- GPL2
- Precise (apparently unfinished), fast, and recompiler (via LLVM) modes

