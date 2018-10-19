When I got as far as implementing the door keys I found myself pondering polymorphism. The door key is essentially the same as the slowdown pill - it's defined as an x,y location on screen which needs to be checked each time the runner moves. If he's moved on top of it, it gets "consumed" in some way.

So I headed off in the direction of creating an interface called "Collectable" which seemed to make sense in this scenario. Both pills and keys are collectable. Obviously there's no class or interface support in C, so I started with the usual approach of using pointers to functions to define the type. I put together an arrangement which allowed the same piece of code to report whether a slowdown pill or a door key had been collected.

But it feels wrong. I'm not stressing over the odd few cycles here and there, or a few wasted bytes of memory, but it really feels like the CPU doesn't have the power for this. And the implementation uses many tens of bytes, which isn't much but it mounts up.

Part of the code I replaced boiled down to this macro:

```
#define IS_VALID_COLLECTABLE(collectable) (collectable.x || collectable.y)
```

which is pretty quick and simple and can be called

```
while( IS_VALID_COLLECTABLE( teleporter->collectable ) )
```

or

```
while( IS_VALID_COLLECTABLE( slowdown->collectable ) )
```

Adding a function to hold the 'x or y' code, plus a structure containing a function pointer to get to that code from a teleporter or slowdown pill, all started to look a bit heavyweight. So I took it all out again.

It's sort of like de-normalising a database. Having been conditioned to do things "the right way," going back and doing it the simple and dumb way to increase efficiency takes a bit of getting used to.

Of course, I'm not sure where the balance point it yet. I might end up putting it all back in again. :)