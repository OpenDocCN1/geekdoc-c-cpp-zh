
## Exercise 8.6

Use the above board, as the basis for a simple game of noughts and crosses (tic-tac-toe).

### Controlling program - main:

This makes use of Miranda's keyboard input directive $+

Start the game by entering 'main' at the Miranda prompt.

```
> move==(num,num)
> main = [System "stty cbreak"] ++
>     [Stdout greeting] ++
>     [Stdout (game $+)] ++
>     [System "stty sane"]
>
> greeting
>   = "\nWelcome to the Noughts and Crosses game\n\n" ++
>   "Please enter moves in the form (x,y) followed by a newline\n" ++
>   "Each number should be either 0, 1 or 2; for example: (1,2)\n\n" ++
>   "Enter your first move now, and further moves after the display:\n"
>
> game:: [move]->[char]
> game ip = xgame ip empty_board
>
> xgame [] brd = []
> xgame ((x,y) : rest) brd
>   = prompt ++ m1, if ss1
>   || don't test s2 here because it will delay printout
>   || of the user's move until the computer move is done
>   ||
>   = prompt ++ m1 ++ xgame rest brd, if (~s1)
>   = prompt ++ "Computer's move:\n" ++ nextmove, otherwise
>   where
>     prompt = clearscreen ++ "Player's move:\n"
>     ++ print_board newboard1
>
>     clearscreen = "\^f"
>     nextmove = print_board newboard2 ++ m2, if ss2
>     = print_board newboard2 ++ m2 ++ xgame rest newboard2, if (~s2)
>     = print_board newboard2 ++ xgame rest newboard2, otherwise
>     (newboard1,s1,ss1,m1) = user_move brd (x,y)
>     (newboard2,s2,ss2,m2) = comp_move newboard1
```

### State:

```
> state == (board, bool, bool, [char])
```

### Board:

```
> abtype board
> with
>   empty_board :: board   || in order to start the game
>   print_board   :: board -> [char]
>   game_over     :: board -> state
>   user_move     :: board -> (num,num) -> state
>   computer_move :: board -> state
```

Represent the board as a list of lists of cells,
where a cell is either Empty or contains a Nought or a Cross:

```
> cell == Empty | Nought | Cross
> board == [[cell]]
```

An empty board has 9 empty cells

```
> empty_board = [ [Empty,Empty,Empty],
>                 [Empty,Empty,Empty],
>                 [Empty,Empty,Empty]
>               ]
```

Print the board:

```
> print_board [row1,row2,row3]
>   = edge ++ printrow1 ++ edge ++ printrow2 ++ edge
>     ++ printrow3 ++ edge
>   where
>     edge = "-----------" ++ "\n"
>     printrow1 = (concat (map showcell row1)) ++ "|\n"
>     printrow2 = (concat (map showcell row2)) ++ "|\n"
>     printrow3 = (concat (map showcell row3)) ++ "|\n"
>     showcell Empty = " | "
>     showcell Nought = " | O "
>     showcell Cross = " | X "
```

Check for "game over".
Find three Noughts or Crosses in a row, column or diagonal
and then indicate who won (computer plays crosses).

```
> game_over brd
>   = (brd,over,msg)
>   where
>   over = cross_wins \/ nought_wins \/ board_full
>   cross_wins = finished Cross
>   nought_wins = finished Nought
>   board_full = ~(member (concat brd) Empty)
>   finished token = or (map (isline token) (rows ++ cols ++ diags))
>   isline x [x,x,x] = True
>   isline x [a,b,c] = False
>   rows = brd
>   cols = transpose brd
>   diags = [ [brd!0!0,brd!1!1,brd!2!2], [brd!0!2,brd!1!1,brd!2!0] ]
>   msg = "Computer won!\n", if cross_wins
>   = "Player won!\n", if nought_wins
>   = "Board Full\n", if board_full
>   = "", otherwise
```

Add the user's move to the board.
But first check if the new cell is on or off the board
then check if the new cell is already occupied.
Then return a four-tuple indicating:

- (i) the new board after the change has been made
- (ii) a boolean to say whether the change was successful
- (iii) a boolean to say whether the program should terminate
- (iv) a string containing an error message if the change failed.

```
> user_move brd (x,y)
>   = (newb,True,True,message2), if over
>   = (newb,success,False,message1), otherwise
>   where
>   (newb,success,message1) = do_move brd (x,y) Nought
>   (b1,over,message2) = game_over newb
```

```
> do_move :: [[cell]]->(num,num)->cell->([ [cell] ], bool, [char])
> do_move brd (x,y) token
>   = (brd,False,"illegal move - off the board\n"),
>     if ((0 <= x < 2) & (0 <= y < 2))
>   = (brd,False,"cell not empty\n"),
>     if brd!x!y != Empty
>   = (newb,True,""), otherwise
>   where
>     newb = simple_move brd (x,y)
>     simple_move [d,e,f] (x,0) = (newcol d x):[e,f]
>     simple_move [d,e,f] (x,1) = d:[newcol e x]:[f]
>     simple_move [d,e,f] (x,2) = d:e:[newcol f x]
>     simple_move [d,e,f] (x,n)
>       = error (seq (force (system "stty sane"))
>                 "out of bounds\n")
>     newcol [cell1,cell2,cell3] 0 = [token,cell2,cell3]
>     newcol [cell1,cell2,cell3] 1 = [cell1,token,cell3]
>     newcol [cell1,cell2,cell3] 2 = [cell1,cell2,token]
>     newcol [cell1,cell2,cell3] n
>       = error (seq (force (system "stty sane"))
>                 "out of bounds\n")
```

Computer move:

- first check whether all positions are full,
- then choose where to put a cross:
- note: there is no attempt to win, just to play honestly!

```
> comp_move b = (newb,False,True,message2), if over
>                 = (newb,success,False,message1),otherwise
>                 where
>                   (newb,success,x,message1) = computer_move b
>                   (b1,over,message2) = game_over newb
>
> computer_move brd
>   = (brd,False,True,"Board full\n"),
>     if ~(member (concat brd) Empty)
>   = hd [ (newb,success,False,m) | i <- [0..2]; j <- [0..2];
>         (newb,success,m) <- [do_move brd (i,j) Cross];
>         (success = True) ], otherwise
```

draw successful moves from a list containing
the results of moves for all values of i and j
