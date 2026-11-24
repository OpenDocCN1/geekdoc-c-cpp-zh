# Exercise 8.6

Use the above board, as the basis for a simple game of noughts and crosses (tic-tac-toe).

>|| Noughts and crosses (tic-tac-toe) game: (Page 1 of 4)

Controlling program - main:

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
>   "Each number should be either 0, 1 or 2; for example: (1,2)\\n\n" ++
>   "Enter your first move now, and further moves after the display:\n"
>
> game:: [move]->[char]
> game ip = xgame ip empty_board
>
> xgame [] brd = []
> xgame ((x,y) : rest) brd
>   = prompt ++ m1, if ss1
>   []
>   || don't test s2 here because it will delay printout
>   || of the user's move until the computer move is done
>   ||
>   = prompt ++ m1 ++ xgame rest brd, if (~s1)
>   = prompt ++ "Computer's move:\n" ++ nextmove, otherwise
>   where
>     prompt = clearscreen ++ "Player's move:\n"
>     ++ print_board newboard1
>
>   clearscreen = "\^f"
>   nextmove = print_board newboard2 ++ m2 , if ss2
>   = print_board newboard2 ++ m2
>   ++ xgame rest newboard2, if (~s2)
>   = print_board newboard2
>
>   ++ xgame rest newboard2, otherwise
>   (newboard1,s1,ss1,m1) = user_move brd (x,y)
>   (newboard2,s2,ss2,m2) = comp_move newboard1
```