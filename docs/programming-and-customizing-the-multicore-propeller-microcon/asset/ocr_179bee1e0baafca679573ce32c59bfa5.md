```
' Issue command to sound core
if (arg2 > 0)
snd.PlaySoundFM(arg1, snd#SHAPE_SINE, arg2,<
    snd#SAMPLE_RATE * arg3, 255, $3579_ADEF )~
```

> **Note:** The call to snd.PlaySound(...) should be on a single line, but due to the restraints of this book's layout, we had to put the code on two lines. Spin does not allow this in most places, and code must be on the same line (comments can be on multiple lines with the {) or {|} syntax).

The call is made to the sound driver with the parameters, and presto—it generates the sound! Thus, the entire process of typing into the serial terminal, user input, tokenization, parsing, and finally command execution are complete!

Before moving on, let's look at the most complex of the commands, which are the graphics commands to the video drivers. Again, it's more of the same: test for the command string, then test for subcommands, parse out the appropriate parameters from the tokens[...] array, and make the calls to the driver. Here's the code:

```
({
NTSC Commands - These commands are processed and issued to NTSC terminal core.

ntsc .pr [string]     - This command prints a single string
                        token to the NTSC terminal.
ntsc .cls             - Clear and home the NTSC terminal.
ntsc .col [num 0..7]  - Set color of NTSC terminal
ntsc .nl              - Print a newline to NTSC terminal.
ntsc .out [num 0..255] - Outputs a single ASCII character to NTSC terminal.
ntsc .sx [num 0..39]  - Sets X cursor position of NTSC terminal.
ntsc .sy [num 0..29]  - Sets Y cursor position of NTSC terminal.
})
elseif ( strcomp( tokens[0], string("NTSC") ) )
```

```
' Case .PR "print"
if ( strcomp( tokens[1], string(".PR") ) or
    strcomp( tokens[1], string(".P") ) )
    term.ntsc.str( tokens[ 2 ] )
    term.ntsc.out( ASCII_CR )
```

```
' Case .CLS "clear screen"
elseif ( strcomp( tokens[1], string(".CLS") ) )
    ' Clear screen
    term.ntsc.out( $00 )
    term.ntsc.newline
    term.ntsc.pstring(@prompt)
    ' Set color to normal
```