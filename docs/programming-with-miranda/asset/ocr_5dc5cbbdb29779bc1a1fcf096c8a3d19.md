# >|| Noughts and crosses game continued (Page 2 of 4)

State:

```
> state == (board, bool, bool, [char])
```

Board:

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
> cell ::= Empty | Nought | Cross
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