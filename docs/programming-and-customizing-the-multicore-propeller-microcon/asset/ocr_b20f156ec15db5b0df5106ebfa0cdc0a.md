The code fragment does not perform any kind of syntactic analysis whatsoever or validation. All we are interested in is stripping delimiters from the string and then breaking out the tokens in the string. For example, here's a sample command line:

```
"sound .play 0, 100, 10"\<RETURN>
```

The parser breaks this into an array of string pointers that looks like this:

```
tokens[0] ->"SOUND",0
tokens[0] ->"PLAY",0
tokens[0] ->"0",0
tokens[0] ->"100",0
tokens[0] ->"10",0
```

... along with computing num_tokens and setting it to 5. Notice that the strings are converted to uppercase and the comma and white space are removed.

# THE COMMAND-LINE INTERFACE

From the user's perspective, the command-line interface is a prompt on the serial terminal running VT100 emulation software. This interface gives the user a powerful terminal editing and rendering capability, if we wish to support the entire VT100 command list.

# VT100 TERMINALS

VT100 is a specification that was developed by Dec Equipment Corp. in the 1970s as a method of how a mainframe or mini-computer would interact with "dumb" terminals. Figure 10-12 shows a vintage VT100 terminal. Back then, people couldn't afford to put complete computers on everyone's desk, so "terminals" were in wide use. The VT100, like many other specifications, is a command language that allows the terminal to draw text on the screen, scroll, change colors, make sounds, and so forth. These capabilities are more than enough to support user input, crude editing, and even games! Thus, most serial terminals support the VT100 standard as we use it. Of course, we aren't using much of the standard. In fact, the only VT100 commands we are using are to clear the screen and home the cursor. The interesting thing about the VT100 commands is how they are sent to the terminal. There are a couple ways to do it, but the most commonly used method is to send the "ESCape" character 27, followed by "[" and then the command string. Thus, most commands look like "ESC[xx...", where xx are ASCII characters. For example, the clear screen command is "2J", so to send this to the terminal, you would send "ESC[2J" to the terminal. This string will not print, but is interpreted by the VT100 emulator and clears the screen. If you are interested in learning more about VT100 commands, try the Wikipedia entry here: http://en.wikipedia.org/wiki/VT100.