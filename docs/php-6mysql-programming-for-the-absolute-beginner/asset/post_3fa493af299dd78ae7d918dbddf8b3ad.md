
```
$itWorked = FALSE;
} // end if
} // end for loop
break;
```

## Determining Starting Values for the Characters

The code steps through the word one letter at a time, placing each letter in the next cell to the right of the previous one. I could have chosen any random cell and checked to see when the code got outside the board range, but this would have involved some complicated and clunky code.

A more elegant solution is to carefully determine what the range of appropriate starting cells are and choose cells within that range. For example, if I’m placing the word elephant (with eight letters) from left to right in a puzzle with a width of 10, zero and one are the only legal columns for the starting “e.” (Remember, computers usually start counting at zero.) If I place elephant in the same puzzle but from right to left, the last two columns (eight and nine) are the only legal options for the “e” character. Once I recognized this fact, I had to figure out how to encode this idea so it could work with any size words in any size puzzle.

> **IN THE REAL WORLD**
> 
> By far the most critical part of this code is the comments at the beginning. Even though I’m a reasonably experienced programmer, it’s easy to get confused when you start solving problems of any reasonable complexity. Just to remind myself, I placed these comments to explain exactly what the parameters of this chunk of code are.
> 
> I referred to these comments many times while I was writing and debugging the code. If I hadn’t given myself clear guidance on what I was trying to do, I would have gotten so lost I probably wouldn’t have been able to write the program.

I need a random value for the row and column to figure out where to place each word. However, that random value must be within an appropriate range based on the word length and board width. By trial and error and some sketches on a white board, I determined that `$boardData["width"] - 1` is the largest column in the game board and that `strlen($theWord)` is the length of the current word in characters.

If I subtract the word length from the board width, I get the largest legal starting value for a left-to-right placement. That’s how I got this slightly scary formula:

```
$newCol = rand(0, $boardData["width"] - 1 - strlen($theWord));
```

The smallest legal starting value for this kind of placement is 0, because column zero always works when you're going right to left and the word is the same size or smaller than the puzzle (which has been established). Row number doesn't matter in an Eastward placement, because any row in the puzzle is legal—all letters are placed on the same row.

Once I know the word's largest and smallest legal starting places, I can randomly generate that starting point knowing that the entire word can be placed there legally as long as it doesn't overlap any other.

I used a `for` loop to pull one character at a time using the `substr()` function. The `for` loop counter ($i) is used to determine the starting character of the substring, which is always one character long. Each character is placed at the same row as the starting character, but at a column offset by the position in the word. Revisit the elephant example: If the starting position chosen is column one, the character E is placed in column one, because E is at the 0th position in the word elephant, and 1 + 0 = 1. When the counter ($i) gets to the letter L, it has the value 1, so it is placed in column two, and so on.

If the formula for choosing the starting place and the plan for placing subsequent letters in place work correctly, you cannot add a letter outside the puzzle board. However, another bad thing could happen if a character from a previously placed word is in a cell that the current word wants. The code checks the current cell on the game board to see its current status. If the cell contains the value "-", it is empty and the new character can be freely placed there. If the cell contains the value that the current word wants to place in the cell, the program can likewise continue without interruption. However, if the cell contains any other character, the loop must exit and the program must reset the board and try again. Do this by setting the $itWorked value to FALSE.

## Printing in the Other Directions

Once you understand how to print words when the direction is East, you see that the other directions are similar. However, I need to figure out each direction's appropriate starting values and what cell to place each letter in. Table 5.2 summarizes these values.

A little explanation of Table 5.2 is in order. Within the table, I identified the minimum and maximum column for each direction, as well as the minimum and maximum row. This was easiest to figure out by writing some examples on graph paper. The placement of each letter is based on the starting row and column, with 1 standing for the position of the current letter within the word. In direction W, I put the letter at position 2 of my word into the randomly chosen starting row, but at the starting column minus 2. This prints the letters from right to left. Work out the other examples on graph paper so you can see how they work.

| | E | W | S | N |
|---|---|---|---|---|
| min Col | 0 | word width | 0 | 0 |
| max Col | board width -1 - word width | board width -1 | board width -1 | board width -1 |
| min Row | 0 | 0 | 0 | word width |
| max Row | board height -1 | board height -1 | board height -1 - word width | board height -1 |
| letter col | start + i | start - i | start | start |
| letter row | start | start | start + i | start - i |

## IN THE REAL WORLD

This is exactly where computer programming becomes mystical for most people. Up to now you've probably been following, but this business of placing the characters has a lot of math in it, and you didn't get to see me struggle with it. It might look to you as if I just knew what the right formulas were. I didn't. I had to think about it carefully *without* the computer turned on. I got out a white board (my favorite programming tool) and some graph paper and tried to figure out what I meant mathematically when I said *write the characters from bottom to top*.

This is hard, but you can do it. The main thing to remember? Turn off the computer. Get some paper and figure out what it is you're trying to tell the computer to do. Then you can start writing code. You may get it wrong (at least I did). But if you've written down your strategy, you can compare what you expected to happen with what did happen, and likely solve even this kind of somewhat mathematical problem.

## Making a Puzzle Board

By the time the fillBoard() function has finished calling addWord() to add all the words, the answer key is complete. Each word is in place and any cell that does not contain one of the words still has a period. The main program copies the current $board variable over to the $key array. The answer key is now ready to be formatted into a form the user can use.

However, rather than writing one function to print the answer key and another to print the finished puzzle, I wrote one function that takes the array as a parameter and creates a long string of HTML code placing that puzzle in a table.

```
function makeBoard($theBoard){
//given a board array, return an HTML table based on the array
global $boardData;
$puzzle = "";
$puzzle .= "<table>\n";
//check logic here
for ($row = 0; $row < $boardData["height"]; $row++){
$puzzle .= "<tr>\n";
for ($col = 0; $col < $boardData["width"]; $col++){
$puzzle .= " <td>$boardData[$row][$col]</td>\n";
} // end col for loop
$puzzle .= "</tr>\n";
} // end row for loop
$puzzle .= "</table>\n";
return $puzzle;
} // end printBoard;
```

Most of the function deals with creating an HTML table, which is stored in the variable $puzzle. Each puzzle row begins by building an HTML <tr> tag and creates a <td></td> pair for each table element. Although I'm not a big fan of using HTML tables for layout, it seems to me that a word search puzzle is a great example of tabular data, so the HTML table is a good formatting choice here.

![](img/0491b556bd59d854a92ff3f00714cc3a_217_0.png)

Sometimes PHP has trouble correctly interpolating two-dimensional arrays. If you find an array is not being correctly interpolated, try two things:

- Surround the array reference in braces as I did in the code in makeBoard()
- Forego interpolation and use concatenation instead. For example, you could have built each cell with the following code:

```
$puzzle .= " <td>{$theBoard[$row][$col]}</td>\n";
```

## Adding the Foil Letters

The puzzle itself can be easily derived from the answer key. Once the words in the list are in place, all it takes to generate a puzzle is replacing the periods with some other random letters. I call these other characters foil letters because it is their job to foil the user. This is actually quite easy compared to the process of adding the words.
