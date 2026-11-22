```
$itWorked = FALSE;
} // end if
} // end for loop
break;
```

# Determining Starting Values for the Characters

The code steps through the word one letter at a time, placing each letter in the next cell to the right of the previous one. I could have chosen any random cell and checked to see when the code got outside the board range, but this would have involved some complicated and clunky code.

A more elegant solution is to carefully determine what the range of appropriate starting cells are and choose cells within that range. For example, if I’m placing the word elephant (with eight letters) from left to right in a puzzle with a width of 10, zero and one are the only legal columns for the starting “e.” (Remember, computers usually start counting at zero.) If I place elephant in the same puzzle but from right to left, the last two columns (eight and nine) are the only legal options for the “e” character. Once I recognized this fact, I had to figure out how to encode this idea so it could work with any size words in any size puzzle.

> **IN THE REAL WORLD**
> 
> By far the most critical part of this code is the comments at the beginning. Even though I’m a reasonably experienced programmer, it’s easy to get confused when you start solving problems of any reasonable complexity. Just to remind myself, I placed these comments to explain exactly what the parameters of this chunk of code are.
> 
> I referred to these comments many times while I was writing and debugging the code. If I hadn’t given myself clear guidance on what I was trying to do, I would have gotten so lost I probably wouldn’t have been able to write the program.

I need a random value for the row and column to figure out where to place each word. However, that random value must be within an appropriate range based on the word length and board width. By trial and error and some sketches on a white board, I determined that `$boardData["width"] - 1` is the largest column in the game board and that `strlen($theWord)` is the length of the current word in characters.

If I subtract the word length from the board width, I get the largest legal starting value for a left-to-right placement. That’s how I got this slightly scary formula: