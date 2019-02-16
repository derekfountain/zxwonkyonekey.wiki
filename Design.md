I've never written a Spectrum game before, so didn't really know what would work and what wouldn't. The process of designing this game was along the lines of trying to envisage what might work, then giving it a try. It was a learning exercise, which I distinguish from that of making it up as I went along on the basis of experience. :) I don't claim I got it right, only that I came up with something which worked given my self imposed parameters.

The gist is as follows:

There's an outer loop in _main()_:

```
 creates the level
 draws it on screen
 set up the runner in starting place
   enter game loop
 tear down level
 was that last level?
   level++, then loop
  or
   game complete
```

The inner loop is the game loop, in _gameloop()_. This is the loop which reads the keyboard, does stuff, checks for collisions, then redraws the screen. This is the interesting bit.

The game loop consists of a sequence of functions called [actions](Key-Actions), called in a carefully defined order. These actions are listed in the _game_actions_ array, which is basically a list of function pointers. Each function is called in sequence. When they've all been called the screen is updated and the game then waits for the next interrupt, locking it to 50Hz. Of course, those functions all need to execute within 1/50th second, otherwise it won't run at 50 frames per second. I did it this way to simplify adding more features. A new feature can be written inside a new action function, which is then added to the list in the best place, and presto!, it just works.

Each action returns a value indicating what it wants to happen - jump, fall, change direction, etc. Each action can optimise the loop by saying "stop processing" which stops the further execution of the list of actions. (It turns out this design [isn't great](https://github.com/derekfountain/zxwonkyonekey/wiki/Design-Fail), but that's how it works.)

So the game loop can be described as:

```
read the keyboard to see if the player has hit the space key
loop over list of action functions
  call action function
  do something based on return code from action function
  maybe stop processing actions? else do the next one
draw the runner
handle scores
handle teleporters
```

The teleporters at the end there shows how the design can fail. The screen update isn't part of the main actions loop, and teleporters need a bit of code to handle their display. I really need to add some structured display update logic to call things which need to be done after the actions loop is finished.