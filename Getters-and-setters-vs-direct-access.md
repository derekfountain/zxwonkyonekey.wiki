I initially wrote the code which handles the runner sprite in a fairly conventional way: a C file contains all the gubbins, including the important sprite data like X position, Y position, which way he's facing, etc., then exported those values to the rest of the code via getter and setter functions.

For example, the function to get which way the sprite is facing:

```
DIRECTION get_runner_facing( void )
{
  return runner.facing;
}
```

This is standard stuff which compiles to this:

```
1056  0185              _get_runner_facing:
1057  0185              ;runner.c:227: return runner.facing;
1058  0185  21 04 00            ld      hl, +(_runner + 0x0004) + 0
1059  0188  6E                  ld      l, (hl)
1060  0189  C9                  ret
```

which is fine - 5 bytes. The call looks like this:

```
1829  05BD  C5                  push    bc
1830  05BE  CD 00 00            call    _get_runner_facing
1831  05C1  5D                  ld      e, l
1832  05C2  C1                  pop     bc
```

6 bytes including the redundant (in this case) saving of BC. Fetching a 16 bit value would take a couple more, but it's still not that bad.

The thing is, it mounts up. If the runner structure is exposed at the C level in the runner.h header:

```
extern RUNNER runner;
```

then the values can be fetched directly, via a macros for neatness:

```
#define         GET_RUNNER_FACING        ((uint8_t)(runner.facing))
```

which compiles to this direct assignment in the RUNNER structure:

```
1835  05C6  3A 03 00            ld      a,((_runner + 0x0004) + 0)
```

So 5 bytes for the function is saved, and 6 bytes for each call becomes 3 bytes (with quite a few T-states saved as well - the CALL alone is 17 Ts).

As of this writing I have 20 calls in the code for get_runner_xpos(), 20 more for get_runner_ypos(), and similar numbers for getting the direction he's facing, whether slowdown is active, his jump status and about a dozen other things. Plus the same again for the setter functions.

I converted them all to direct access macros and saved about 242 bytes. Which isn't much on this machine I'm typing on (with 32GB of RAM) but on a Spectrum that's a lot of memory. The cost is the exposing of the runner structure to the whole program which would generally be a no-no, but on such limited hardware it looks like a required compromise.