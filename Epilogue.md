I released the game in February 2019 with [this announcement](https://spectrumcomputing.co.uk/forums/viewtopic.php?f=3&t=1335) at Spectrum Computing. I wasn't sure what to expect. Would anyone even take an interest, let alone play it?

They did. Almost everyone said was excellent. An simple, original idea, well implemented and enjoyable to play. Difficulty, bugs and unintended shortcuts in gameplay were discussed, people made RZX recordings of it and someone even went as far as finding an infinite time poke. I was honestly hoping that maybe half a dozen people might appreciate it as a first effort; the response I actually got just blew me away.

There were no serious bug reports, as such. No one reported lockups or crashes. There was an issue with keys and pills being collected, then the next level starting, then the game timing out and restarting, leaving the collected objects not restored properly. I fixed that (issue 28). The music, despite my best uneducated efforts, was out of tune. Someone offered the correct duration values for the notes in the player (issue 26).

Gameplay-wise, it was widely considered too hard, so that's a lesson for the future. There were a number of shortcuts in the levels I hadn't spotted during development. I guess someone else play testing it is the solution to that. It was possible in several places to jump out of one side of the screen and appear in the other, causing egregious shortcuts in one or two places. I put a screen boundary check in to stop that, albeit at the expense of some clock cycles in the main loop. It was observed that the music makes it drop 1 frame in 4, which annoyed me because 50fps was an initial design goal (issue 29). Other than that it stood up well to a bunch of middle aged blokes playing it like they were 15 year olds.

Spectrum Computing added it to their ZXDB database of games. Its entry is [here](https://spectrumcomputing.co.uk/index.php?cat=96&id=34686). I'm very proud of it. :)

***

**v1.01 - 2nd March 2019**

I updated the latest release to 1.01 to include these fixes:

* Correct the music note duration values
* Fix level 1 escapes
* Fix level 2 escapes
* Stop movement from one side of screen to the other
* Fix bug which prevented collected items reappearing on game restart

After some thought and a code review I decided not to change the levels other than fixing the escapes. It's too hard for most people, but that's how I designed it. Time will judge me on the game just as it is. :)