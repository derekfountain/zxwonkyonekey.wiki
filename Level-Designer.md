It turns out that one of the hardest parts of game development is level design. Designing puzzles and challenges which are entertaining but not so difficult that the player loses interest is really, really hard. I guess some people are good at this; I'm not sure I am.

The thing I deduced quite early on is that a level designer tool makes life an awful lot easier. After I'd done level 0, and was looking at starting level 1, I wrote one for this project. It's far from brilliant, but it doesn't need to be. It's not part of the game and isn't user facing. Good enough is good enough.

I wrote it in Tcl/Tk, and it looks like this:

![Level designer](https://github.com/derekfountain/zxwonkyonekey/blob/master/media/wiki/images/level_designer1.png)

It's a grid of 32x24 squares, the colour of which can be switched by clicking the mouse buttons. A white square is a solid platform block, a yellow square is a solid block designed to be stacked one on top of the other, and red is a jumper. The designer doesn't do the finish point, teleporters or doors, those get added by hand afterwards.

Each time a block is changed the designer code re-writes the assembly listing file which is its output (and it's input). Each block is written out as 4 data bytes which make up an "AT x,y <block>" SP1 print string command, like this:

```
        defb 0x16, 0x00, 0x00   ; AT 0,0
        defb 0x80 ; solidh
```

So 4 bytes per block. That's terribly inefficient; SP1's print commands are very flexible and can use counts, and runs of characters, and all sorts. If I were pushed for memory space in the Spectrum I could probably get the level data down to half its current size quite easily.

For my next game, whatever and whenever that might be, I'd put more effort into the level designer. It needs to be able to manage all features of the level, scoring, colours, everything. Wonky's one is adequate given this game is just a learning exercise, but the tool is more important than you might think.