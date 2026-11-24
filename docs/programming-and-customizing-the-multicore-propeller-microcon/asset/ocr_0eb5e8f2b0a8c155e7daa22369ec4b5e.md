# VGA COMMANDS

These commands are processed and issued to the VGA terminal core.

+   vga .pr (string) This command prints a single string token to the VGA terminal
+   vga .cls Clears and homes the VGA terminal
+   vga .col (num 0..7) Sets the color of the VGA terminal
+   vga .nl Prints a newline to the VGA terminal
+   vga .out (num 0..255) Outputs a single ASCII character to the VGA terminal
+   vga .sx (num 0..31) Sets the X cursor position of the VGA terminal
+   vga .sy (num 0..14) Sets the Y cursor position of the VGA terminal

# SOUND COMMANDS

These commands control the sound driver core and play simple tones on up to five channels.

+   snd .play (channel 0..4), {frequency 0..5000}, {duration in sec 0..255} Plays the note on the requested channel, with sent frequency and duration
+   snd .stop (channel 0..4) Stops the requested channel
+   snd .stopall Stops all channels

# KEYBOARD COMMANDS

These commands are used to read the state of the keyboard.

+   kbd .reset Resets the keyboard
+   kbd .gotkey Tests if a key is buffered in the driver
+   kbd .key (Until local keypress on terminal) Prints keys from the keyboard to the local terminal until a local terminal key is pressed
+   kbd .keystate {Keycode to test state 0..255} Prints TRUE/FALSE if a special keyboard key (button) is down

If you have trouble getting any of the commands to work, simply review the code and make sure you are entering the parameters correctly for the parser to process them properly.