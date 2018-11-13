While writing this game code I didn't really attempt to be economical with memory. It didn't really matter at first, and in fact I got quite a long way before I needed to even start thinking about it. This was a sensible approach; it makes more sense to get development going and see how the game comes together before optimising it in any way.

# Monitoring at Build Time

As things moved on I started getting nervous. Each crash indicated a bug, and when I couldn't see the bug pretty much immediately I started worrying that I'd hit the memory limit and was smashing my stack or something. So I added a little script to the end of the build process which plucks a few salient values from the compiler-generated memory map and makes a crude calculation of how much memory is left. It looks like this:

```
Compiled code size is        9335  (0x2477) bytes
Compiled data size is         877  (0x036D) bytes
Read only user data size is  2333  (0x091D) bytes

Stack comes down to         52736  (0xCE00)
Heap starts at              51152  (0xC7D0)
                            =====
Free memory                  1584  (0x0630)
```

The compiled size is the size in bytes of the code section produced by the compiler. That's basically how big the program is. Data is initialised data size, so that's my levels and graphics data.

The interesting values are the last 3. The stack pointer starts at a certain memory location and has a set maximum size (both set by pragmas). So I can tell where the stack comes down to in memory. The heap starts at the point above the program and its data, going upwards. The gap between the heap and the top of the stack is as much room as there is left in memory.

All very crude - this doesn't take into account of how much heap space is actually used at runtime (only SP1 uses heap, and only then a few dozen bytes, so it's not a huge burden), and the stack top is a theoretical maximum which I don't really get anywhere near as the game code stands. But it's a useful indicator and lets me know when things are getting tight.

# Moving data structures

1584 bytes, as shown, was getting a bit close for comfort. Once the heap and stack had grown a bit there'd be less than 1KB at runtime. I decided the easiest way of reclaiming some memory was to move things about a bit.

I started with this:

```
...
|               |
|---------------|
|0xD000  53248  | Z88DK program's stack
|...            | 512 bytes, way more than I need
|0xCE00  52736  |
|---------------| 
|               |
|               | Free memory
|               |
|---------------|
|XXXXXXXXXXXXXXX|
|XXXXXXXXXXXXXXX| Z88DK heap memory
|XXXXXXXXXXXXXXX|
|XXXXXXXXXXXXXXX|
|---------------|
|               | Z88DK BSS section  (CRT_BSS_DATA)
|               | Z88DK DATA section (CRT_ORG_DATA)
|---------------| ^^^
|               |
|0x8000  32768  | Z88DK compiled C   (CRT_ORG_CODE)
|---------------|
| LOWER MEMORY  |
| down to the   | Free memory
| screen area   |
...
```

The levels data structures were in the DATA section, because that's where the Z88DK compiler puts statically defined data. I decided to move that level data to below 0x8000, which on the Spectrum is considered "lower memory" which is slower to access than the top 32KB due to the way the hardware handles the screen. This makes it a good place to store seldom used data like levels.

This is done by creating a new section for the compiler. You can only do this is assembly language files (although it's possible to do just about anything given the way the compiler can manage snippets of ASM). This bit turned out as simple as adding this:

```
SECTION LEVEL_DATA
ORG 25000
```

to the top of my levels_data.asm source file. The assembler then creates a new section, and any bytes assembled into that section get placed in memory by the final executable at the given origin - address 25000 in this case. As this data block gets bigger it'll grow up towards the start of my program at 0x8000, but if it hits that point I suspect it'll be pretty obvious it's done so!

A bit more tinkering about and I end up with this guidance from the build:

```
Compiled code size is        9335  (0x2477) bytes
Compiled data size is         909  (0x038D) bytes
Read only user data size is   263  (0x0107) bytes

Stack comes down to         52736  (0xCE00)
Heap starts at              49114  (0xBFDA)
                            =====
Free memory                  3622  (0x0E26)
```

The compiler's read only data section has shrunk by a couple of KB because the level data has been put elsewhere. I now have 3.5KB free for the program and other data to grow into, and the 2 new levels I wanted to add at this point would now go into lower memory anyway. Given the limited scale of the project this was as much memory reclamation as I needed to bother with.

On the retro computing sites I see developers working with programs where they have a few dozen bytes free. I'm not quite at that level as yet. :)