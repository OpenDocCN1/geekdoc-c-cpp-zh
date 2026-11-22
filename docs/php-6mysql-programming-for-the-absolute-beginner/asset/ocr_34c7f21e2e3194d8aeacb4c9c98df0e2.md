The $legalBoard variable describes whether you currently have a legal board. Its value will begin as FALSE, and when we have a completed board, it will become TRUE. This mechanism allows the program to try several times until it gets a legal board.

```
$legalBoard = FALSE;
```

The main thrust of the program is a simple while loop:

```
//keep trying to build a board until you get a legal result
while ($legalBoard == FALSE){
    clearBoard();
    $legalBoard = fillBoard();
} // end while
```

The program will clear the board, and run the fillBoard() method. This method returns a Boolean value: TRUE if it was able to create a legal game board, or FALSE if there was some problem. This process is continued until there is a legal board.

Once there is a legal board in place, the rest of the code prints the board out and prepares an answer key:

```
//make the answer key
$key = $board;
$keyPuzzle = makeBoard($key);

//make the final puzzle
addFoils();
$puzzle = makeBoard($board);

//print out the result page
printPuzzle();

} // end parsed list if
} // end word list exists if
```

You should be able to tell the general program flow even if you don't understand exactly how things happen. The main section of a well-defined program should give you a bird's eye view of the action. Most of the details are delegated to functions. Since the functions are reasonably well named, you can get an overview of the program first without worrying about functional details. That's a good design principle.

Most of the remaining chapter is devoted to explaining how these functions work. Try to make sure you've got the basic gist of the program's flow; then you see how all of it is done.