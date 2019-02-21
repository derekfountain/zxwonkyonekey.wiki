The game is written in C and requires a fairly recent [Z88DK]() installation to compile. At least 1.99C. I've only ever built it on Linux so if you use Windows for Z88DK you're kinda on your own. :) You'll need _Perl_ and _Tcl_ installed because the build process contains scripts which require those languages. Also, the build assumes you're using _bash_ and GNU _make_.

Create a directory:

```
>mkdir wonky
>cd wonky
```

Recursively clone the project - you need the BE subproject even though you probably won't be using it:

```
>git clone --recurse-submodules https://github.com/derekfountain/zxwonkyonekey.git
```

Change to the source directory:

```
>cd zxwonkyonekey/src
```

Run make with enough jobs to keep your machine busy:

```
>make -j12
```

It takes several minutes because the Z88DK optimiser is slow. Optimisation is necessary because it only just fits in the Spectrum's memory. If you turn optimisation off it'll compile much quicker but crash when you try to run it. :)

Run it with your favourite emulator:

```
>fuse -t wonky.tap
```

