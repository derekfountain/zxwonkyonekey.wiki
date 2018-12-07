As described in the [Design](Design) page, the main loop in the game code runs through a list of function pointers calling the pointed to function. The whole list represents the game code for one cycle, and needs to complete inside 20ms to keep the game at 50 frames per second.

Each function is called, somewhat incorrectly, a "key action". (The early code has these functions responding to key presses, hence the name. They should really be "game actions" or something more generic.) Most of these are in the key_action.c file, but there's a few elsewhere in the code where it seemed to make sense to keep them local to their functional block for higher cohesion.

Each key action function has this signature:

```
PROCESSING_FLAG func( void* data, GAME_ACTION* output_action );
```
The function is passed a pointer to some function specific data, which turned out to be a mistake because in practise each key action function is really passed the game state structure. Hence the first line of almost all the key action functions is:

```
GAME_STATE* game_state = (GAME_STATE*)data;
```

Since almost every key action function is inevitably coupled to the game state structure it would make more sense not to bother passing the argument and have the function fetch the game state via a getter. Oh well, it was a good idea at the time. :)

Each key action returns two values. The first goes back in the output_action value, passed in by reference. This value, of type GAME_ACTION, indicates what the main game loop is supposed to do: move the player left or right, set a jump animation going, act on doors opening and closing, react to a slowdown pill, etc. See the GAME_ACTION enum in action.h. This felt like a good idea at the time: one bit of code looked at the status of the game and decided what should happen next, while the code it returned to decided how, and indeed whether, to implement that required action. This still seems like a useful decoupling, but as things got more complicated I found myself returning from the key action function, then jumping straight back into code which had to go and recalculate exactly the same stuff the key action function had in order to take action based on it. Repeating calculations is expensive on a Spectrum, as is storing away the results of that calculation for later use. Implementing a command pattern would be _really_ expensive. So I found myself implementing key action functions which decide what needs doing, and then do it themselves. That breaks the design and will hinder things quite badly if some other piece of code needs to run the same implementation, but it's too expensive to do it the correct way.

The second key action return value goes back in the function's return. This is a flag which indicates whether the key action function wants the list of key actions to complete or not. In most cases it won't care but in some cases it will. For example, if the key action function test_for_finish() finds the player has got to the end of the level there's no point in completing the other functions in the cycle.