# SERIAL COMMUNICATIONS, PARSING, AND TOKENIZATION

After initialization, the code immediately falls into the main repeat loop, which begins with the following code:

```
repeat
  ' Attempt to retrieve character from serial terminal
  ch := serial.rxcheck
  ' Character ready in receive buffer?
  if ( ch <> -1 )
    ' Process character, test for carriage return,
    ' or basic EDITing characters like back space
  case ch
  .
  .
  .
```

This code is more or less the input port to the program. The call to serial.rxcheck checks if a character is ready in the receive buffer; if so, returns it; otherwise, it returns -1. If a character is received, the case ch statement is entered, which has three primary cases:

Case 1: Is the character a non-edit character and non-return? If so, simply insert it into the edit buffer and echo it out on the serial terminal. This is actually the last case in the code itself, and is part of the other case (default for you C/C++ programmers). Here's the code:

```
other:
  ' Insert character into command buffer for processing
  input_buf[ ++input_buf_index ] := ch
  ' Echo character to terminal (terminal must be
  ' in non ECHO mode, otherwise you will see input 2x!)
  serial.tx( ch )
```

Case 2: Is the character an "editing" character, such as <BACK_SPACE>? If so, erase the character in the buffer and echo it out as well. This gives the user a crude edit feature; he can at least back up a bit and retype something. Here's the code for that:

```
ASCII_BS:   ' Backspace edit command
  ' Insert null
  if ( input_buf_index >= 0 )
    input_buf[ input_buf_index-- ] := ASCII_NULL
  ' Echo character
  serial.tx( ch )
```