When I came to add the scoring code I found myself needing to print number values on screen. The SP1 library contains the print function, so I just needed the bit which converts the numeric values to a string in a buffer. In short I needed _sprintf()_.

The desired output is:

```
Score: 00385
Bonus: 01000
```

No problem, Z88DK has sprintf(), but it's a big and expensive function on a Spectrum. So my first attempt was to use the _utoa()_ function to do the value-to-ASCII conversion, which works fine but doesn't provide left side zero padding.

I was concerned about the size of sprintf(). So let's check.

Calling _utoa()_ (without zero padding) to build the string and print it using SP1's print string produced a binary of total size 12854 bytes. Replacing that code with a single call to _sprintf()_ increased it to 13471 - and 1300 bytes is a _lot_ on a Spectrum! Z88DK allows you to tune the _printf()_ code by specifying in a pragma which conversions you want. I need %c and %u for the single char SP1 positioning control code values and the unsigned values of the score and bonus. Adding that pragma to my zpragma.inc file:

`#pragma printf = "%c %u"`

reduced the total build size to 12961. 500 bytes is a big saving and that's only about 100 bytes bigger than the plain utoa() call, but it still feels rather expensive.

OK, so it's worth trying the manual padding approach: prefill the print buffer, run utoa(), check its size, then copy it into place. Like this:

```
  scoring_print_string[0] = '\x16';
  scoring_print_string[1] = score_screen_data->level_score_y;
  scoring_print_string[2] = score_screen_data->level_score_x;
  scoring_print_string[3] = '0';
  scoring_print_string[4] = '0';
  scoring_print_string[5] = '0';
  scoring_print_string[6] = '0';
  scoring_print_string[7] = '0';
  utoa( level_score, buf, 10 );
  buf_len = strlen(buf);
  strcpy( (&(scoring_print_string[3]))+5-buf_len, buf);

  scoring_print_string[8] = '\x16';
  scoring_print_string[9] = score_screen_data->bonus_score_y;
  scoring_print_string[10] = score_screen_data->bonus_score_x;
  scoring_print_string[11] = '0';
  scoring_print_string[12] = '0';
  scoring_print_string[13] = '0';
  scoring_print_string[14] = '0';
  scoring_print_string[15] = '0';
  scoring_print_string[16] = '\0';
  utoa( level_score, buf, 10 );
  buf_len = strlen(buf);
  strcpy( (&(scoring_print_string[11]))+5-buf_len, buf);
```

That came out at 12950 bytes, much the same as the optimised sprintf()! Looking at the generated ASM code I see all those presets are a bit expensive - sequences of loading HL, then loading a byte into (HL) - so try harder:

```
    scoring_print_string[0] = '\x16';
    scoring_print_string[1] = score_screen_data->level_score_y;
    scoring_print_string[2] = score_screen_data->level_score_x;
    memset( &(scoring_print_string[3]), '0', 5);
    utoa( level_score, buf, 10 );
    strcpy( (&(scoring_print_string[3]))+5-strlen(buf), buf);

    scoring_print_string[8] = '\x16';
    scoring_print_string[9] = score_screen_data->bonus_score_y;
    scoring_print_string[10] = score_screen_data->bonus_score_x;
    memset( &(scoring_print_string[11]), '0', 5);
    scoring_print_string[16] = '\0';
    utoa( level_score, buf, 10 );
    strcpy( (&(scoring_print_string[11]))+5-strlen(buf), buf);
```

Still no good! That's comes out at 12952. I notice that _memset()_ and _strcpy()_ are both inlined in the generated code, which is caused by this in string.h:

```
   #ifndef __DISABLE_BUILTIN_STRCPY
   #undef  strcpy
   #define strcpy(dst, src)       __builtin_strcpy(dst, src)
   #endif
```

There's one for _memset()_ too. These tighter functions built in to the compiler are preferable because they take up less space and execute quicker than building a call to the normal library function, sorting out the stack and so on, but for copies and sets of just a handful of bytes they're still less efficient than simple assignment, as we see here.

But all that's not the problem here. The problem is the _utoa()_ function from here:

```
libsrc/_DEVELOPMENT/stdlib/z80/asm_utoa.asm
```

which weighs in at a hefty 738 bytes (object file size). That radix stuff pulls in some extra maths bits and pieces like long division subroutines. Net effect is that it's almost as big as the _printf()_ engine. So I checked the _printf()_ engine, and sure enough, in libsrc/_DEVELOPMENT/stdio/z80/output_helpers/__stdio_printf_number_tail_int.asm:

```
   call asm1_utoa
```

So all I'm doing here with my version is setting up a string in memory much the same way that the _printf()_ engine does it, _utoa()_ call included.

One more thing to check: if I write my own version of _utoa()_ (in C) can I get it any smaller? I produced this:

```
void my_utoa( uint16_t i, uint8_t* next_char )
{
  do
  {
    *next_char = (i % 10) + '0';
    next_char--;
    i = i / 10;
  } while(i);

  return;
}
```

and the whole program came out at 12940 bytes. So no significant improvement. The compiler uses utility functions to do the modulo and division operations, so those are quite expensive.

So all permutations lead to pretty much the same result, in which case I might as well stick with the optimised sprintf() call. It's not significantly more expensive than other options, and way more readable and reliable.

Only, after starting this long discussion on this topic [here](https://spectrumcomputing.co.uk/forums/viewtopic.php?f=6&t=1031) it became apparent that the best option was Z88DK's internal utoa() function. So I used that. :)