TODO:
- Include MAME tests with Mac IIx driver for comparison (I can get it running but it's a pain in the arse to make floppy images for every single thing so the emulated system can access them)
- Include other Mac emulators I can get my hands on (need to get QEMU working, PC Emulator, SoftMac, Executor, Fusion, Mini vMac)
- Figure out why every second thing in BasiliskII gives a type 3 error with a random illegal instruction if I launch things more than once, or one thing after launching another thing (I swear BasiliskII worked better than that)
- Test SheepShaver (and also BII once I get it working better) with different configurations: JIT on/off, Old World/New World ROM, maybe different OSes, different screen resolutions, different QuickTime versions, turn gfxaccel on and off to see if it ever makes a difference
- Make sure the games I'm testing aren't corrupted, many of them I took from backup CDs I found lying in my shelf dating back to like 2002 when I was a youngin with a real Mac

There is also one available [here](http://emaculation.com/doku.php/compatibility_sheet). Everyone's results may vary, of course, as may my own to that article. Basically because I have shitty luck with everything in life, I will always get the worst results from emulation possible. Therefore if I get anything working, it should be near-guaranteed to work for anyone else.

Speaking of shitty luck, **do not trust the Basilisk II tests at the moment**. I fucked up something bigtime.

So anyway, let's meet the host system!  
System76 Gazelle Professional (gazp7)  
CPU: Intel i7-3720QM @ 2.6GHz  
RAM: 16GB  
GPU: Intel HD Graphics 4000  
OS: Xubuntu 17.04 (64-bit)
DE: Xfce 4.12  
Kernel: 4.10.0-33  

Guest configurations:  
BasiliskII 2017-Oct-04 (SDL audio/video)
Screen: Windowed 1600x900  
Network: sheep_net  
ROM: Quadra 950  
RAM: 512MB  
Model: Quadra (14)  
CPU: 68040  
FPU: Yes  
JIT: Yes
OS: Mac OS 8.1
Ignore SIGSEGV: Yes
Idle  wait: Yes

SheepShaver 2017-Oct-04 (SDL audio/video)  
Screen: Windowed 1600x900  
Network: sheep_net  
ROM: Power Mac 7200/7500/8500/9500  
RAM: 1GB  
QuickDraw acceleration: Yes  
Ignore SIGSEGV: Yes  
Ignore illegal instructions: Yes  
JIT: Yes  
JIT 68k: No  
Idle wait: Yes  
OS: Mac OS 9.0.4  
QuickTime: 4.1.2

But enough about those two, let's get on with the testing. I've decided to put it here:
https://docs.google.com/spreadsheets/d/15WjU16VicMyP4kuEnGeFWoGxDtw6ud6kUqwBtjiHQsY/edit?usp=sharing  
The "BasiliskII" and "SheepShaver" columns are a rating out of 5 with the meaning being such:  
1: Crashes/freezes/hangs emulator, otherwise requiring restart of whole system  
2: Doesn't run, but doesn't crash the rest of the system; or runs but does nothing  
3: Runs with severe issues (crashing, hanging, etc)  
4: Works with minor issues  
5: Works properly  
Other columns should be self explanatory, but if they aren't, they are the name and version of the app/game being tested, which emulator they were tested on (PPC apps have a "N/A (PPC)" in the BasiliskII results column since you can't exactly run PPC code on a 68K emulator), some general notes, and then for your convenience there's what system requirements I can find so you know if your particular setup isn't going to work. Also year and URL so you can try them yourself if they're a free/shareware download or I'm just a huge nerd and like cataloguing things okay?
A lot of games refer to physical screen sizes (12 inches, 14 inches, etc) in their documentation. Presumably this is actually a screen resolution requirement.

Do HyperCard stacks go in the list as usual, or do I put them under the list entry for HyperCard? Hmm... I hate decision making.