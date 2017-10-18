While I appreciate that there's an emulator that's as unstable as I am, it does get in the way of me trying to enjoy some nostalgic games and whatnot. I want to optimize these two for stability and compatibility. My goal here is to never have the emulator crash or hang. 

A lot of guides out there, for what guides there are with these two emulators, seem to just tell you to go with options that would have been better off with older versions or with older computers, or just easy enough to explain, or they don't explain them at all and they turn out to be wrong. They don't focus on getting the optimal Mac emulation experience.

This page, then, is a project if you will of sorts to figure out which settings are the best to achieve this goal. It makes sense to me that people would want all this by default, and if and only if it's too slow for them do they start tweaking options to make it faster at the expense of other things.

At the moment these are just based off my experiences, not digging into the actual code. So it might be entirely wrong. I'm sorry if I'm wrong.

# BasiliskII

## Compilation settings
- If you're on modern Linux you really want to use --enable-sdl-audio. Do you really want to have to use padsp to execute SheepShaver every time? No need for that legacy stuff. I mean, SDL1.2 is kinda legacy too, but that's another story.
- Use --enable-addressing=banks to ensure BasiliskII uses virtual memory only, and doesn't do any crap which forces you to mess with mmap settings or run as root to expose a security risk. Though if you leave it as default it should choose that anyway.
- It won't compile with --with-libvhd. You can try it, and if it works for you, lucky you. But it probably won't.
## Preferences

## OS installation
- Do NOT install the A/ROSE extension, if it is there you'll get a 10 error and be forced to restart on startup. And it doesn't seem to care if you hold Shift or Space or whatever else, so you'll need to boot into another installation of Mac OS to fix it.
- If you leave the SystemAV extension enabled, there seems to be an issue with launching games more than once, where you get type 3 errors everywhere, and sometimes you just get type 3 errors, and it's basically nasty and leaves a lot of things unplayable. Unfortunately the Monitors & Sound control panel needs it, and the Screen control panel won't work, so you'll have to use the Control Strip to switch colour depths.
EDIT: Disregard that, it was something else. But I'm on to something here. I swear.
- If you're using sheep_net.ko it doesn't seem to like DHCP, and attempting to view a website will probably just hang Basilisk.

# SheepShaver

## Compilation settings
- If you're on modern Linux you really want to use --enable-sdl-audio. Do you really want to have to use padsp to execute SheepShaver every time? No need for that legacy stuff. I mean, SDL1.2 is kinda legacy too, but that's another story.
- The word on the streets is that SDL is more stable for fullscreen mode and X (not SDL) is more stable in windowed mode. Is that even true at all? Seems weird. I want to find out more about this. If it is true I want to know why, at the very least.
- JIT seems to be safe, so you might as well leave that on since it's the default. Actually, I couldn't get it to compile with --disable-jit.
- Looks like if you enable VOSF, the emulator sometimes hangs randomly if you leave it alone just sitting there doing nothing. Better disable VOSF. Edit: Actually, that happens without VOSF, too. I wish I knew what caused that...

## Preferences
### ROM
QuickTime doesn't like New World ROMs, and when running under one, says it can't decode anything. Or maybe I'm just unlucky. It's still an emulation bug because QuickTime can run on a G3 or whatever just fine in real life and would never break horribly for everyone, it's QuickTime after all.

Anyway, I'm just personally having better success with old world ROMs. I find that a lot of them have issues with restarting from inside the emulated system, they'll just hang to a gray screen after the shutdown part. 

Power Mac 6500 seems to work the most so far, and the Happy Mac is in colour too so that's nice. I like the Happy Mac. I wish other computers had stuff like that. Though, sometimes when you reboot, the next time you open QuickTime you get spammed with illegal instructions and the emulated system hangs...

Power Mac 8600/9600 v2 ROM don't like being rebooted, and outright segfaults SheepShaver after spewing a lot of illegal instructions after rebooting.

I think overall it might be best to avoid restarting the emulated system if possible. For now.

PowerBook G3 and the newer revision of Power Mac 7100 ROMs don't seem to work at all.

TODO Make a compatibility list for all known ROMs, check for QuickTime compatibility and restart compatibility

### Network
If you're on 64-bit Linux there's an issue where slirp basically doesn't work. By doesn't work I mean all web browsers will crash SheepShaver if you try to go anywhere. You'll need sheep_net in that case.
### JIT
As I said earlier, JIT is the default and seems to be safe. 68K JIT though... I dunno. Is it still experimental? I leave it off because the worst that can happen is that it might be a bit slower, and SheepShaver is going to be faster than original hardware anyway.
### Ignore SIGSEGV/illegal instructions
Hmm... you can either have SheepShaver crash when something goes wrong, or you can have it... not crash and just not run the offending program. 🤔🤔🤔🤔🤔🤔🤔🤔🤔🤔🤔🤔🤔🤔🤔🤔🤔🤔🤔🤔

It'll probably crash anyway, though, but I feel it doesn't hurt to turn these options on. Maybe if you're developing SheepShaver or a Mac application you might turn these off, but then you probably already know what you're doing.
### Graphics
- I haven't even tried turning off QuickDraw acceleration. It does do something (it's referenced in video_vosf.h and gfxaccel.cpp), so I should figure out what it actually does at some point.
- Set refresh rate to 60Hz, don't be a dork. Why is that frameskip even a thing? _Why_ the heck is 15Hz the default?
### RAM
You'll need at least 32MB of RAM for Mac OS 9, I would suggest at least 64MB if you really want to be stingy and use the least amount possible, because you want to actually run applications. ...You do, right? Anyway, it's really just a matter of your host system. I can give it the maximum of 1GB, so I do. The only disadvantage I can see from doing this is that TechTool Pro 2 takes longer to do RAM tests.

You might be able to get away with 16MB for 7.5.5 I guess.
## OS installation
### Version
- When MMU is implemented one day, 9.1 and above would be the best option, because it touts stability as one of its new improvements, probably using the MMU. Until then, you want at least 8.6, which is when they added a nanokernel which makes things more stable (IIRC they added protected memory). You'll need 8.6 or higher anyway for Classilla.
- Mac OS 9 adds support for Carbon apps. I thought 8.6 could do Carbon, maybe I'm misremembering.
- If you insist on using System 7.5.3, you might as well update to 7.5.5 which also adds more stability.
### QuickTime
- The last version of QuickTime you can get for Mac OS 9 is 6.0.3, 5.0.5 being the lastest version if you're still on 8.5.
- I seem to recall QuickTime 5 didn't work well for me though, so I ended up using QuickTime 4.1.2 instead. I need to go back and re-test all the versions though since there's probably a thing that requires QT5.
### Essentials
- You'll want StuffIt Expander to open anything, in case you forgot. Version 5.5 works just fine.
- You probably want Acrobat Reader (for some documentation) and QuickTime Player, but any game/app that uses those tends to include them, particularly if they come on a CD.
- I can't seem to get MacsBug to do anything. It'll save you from hard crashes though, in theory, if it does something. If you do and it gets invoked (you'll know it when it does), you can type ES to exit to Finder (force quitting an application if it crashed), or RB to reboot. Or G to exit MacsBug, but that won't do much unless you invoked it manually, and SheepShaver doesn't emulate the Power key or the interrupt switch to my knowledge so I'm not sure how you would. Also, you can type "error #_n_" to look up error number _n_, which is neat I guess. I guess I should link to this: https://tidbits.com/article/5118