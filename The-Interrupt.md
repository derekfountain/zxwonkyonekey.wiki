The game doesn't use the Spectrum's interrupt a great deal. SP1 doesn't rely on interrupts for anti-flicker synchronisation with the border, so other than running with interrupts enabled so the HALT instruction at the end of the main loop can lock the Z80 to 50 frames per second there's not much for the interrupt to do.

There is, in fact, an interrupt service routine. It's enabled and defined in int.c, as per my [Z88DK interrupts guide](https://github.com/z88dk/z88dk/blob/master/doc/ZXSpectrumZSDCCnewlib_08_Interrupts.md). The main thing it does is increment a ticker value, which counts up from 0 to 65535 at 50 ticks per second. The main purpose of this is a simple time sync value, which is useful in the tracing.

That ticker is accessible to all the code via this macro in int.h:

```
#define GET_TICKER ((uint16_t)intrinsic_load16(_ticker))
```

Note how it's wrapped in a function to make the 16 bit load atomic. This forces a 16 bit transfer from memory. Without this, when the ticker value is read by some bit of client code it might happen in 2 8-bit loads: the first 8 bits would be transferred in one instruction, then the second 8 bits would be transferred in a second instruction. If the interrupt happened between those, the value read by the client part of the code would get half of one value and half of an updated value. This did happen occasionally and it was very puzzling until I worked out what was happening. The intrinsic_load16() wrapper ensures the 16 load is always atomic:

```
ld	hl,(_ticker)
```

The interrupt routine also provides a number of coarser grained timers. It fires every 20ms, so a timer at 100ms needs to count off 5 ticks of the 50Hz timer before it's time to run. This is just done by the ISR setting a flag which is spotted by the game loop.