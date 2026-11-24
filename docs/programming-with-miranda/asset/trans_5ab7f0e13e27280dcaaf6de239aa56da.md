

## 练习 8.6

使用上面的棋盘，作为简单的井字棋（圈叉棋）的基础。

### 控制程序 - main：

这使用了 Miranda 的键盘输入指令 $+

在 Miranda 提示符处输入 'main' 来开始游戏。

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

### 状态：

```
> state == (board, bool, bool, [char])
```

### 棋盘：

```
> abtype board
> with
>   empty_board :: board   || in order to start the game
>   print_board   :: board -> [char]
>   game_over     :: board -> state
>   user_move     :: board -> (num,num) -> state
>   computer_move :: board -> state
```

将棋盘表示为单元格的列表的列表，其中单元格要么是 Empty（空），要么包含 Nought（圈）或 Cross（叉）：

```
> cell == Empty | Nought | Cross
> board == [[cell]]
```

空棋盘有 9 个空单元格

```
> empty_board = [ [Empty,Empty,Empty],
>                 [Empty,Empty,Empty],
>                 [Empty,Empty,Empty]
>               ]
```

打印棋盘：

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

检查“游戏结束”。
找出一行、一列或一条对角线上的三个 Nought 或 Cross，然后指示谁赢了（电脑使用 Cross）。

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

将用户的移动添加到棋盘。
但首先检查新单元格是否在棋盘上或棋盘外，然后检查新单元格是否已被占用。
然后返回一个四元组，指示：

- (i) 更改后的新棋盘
- (ii) 一个布尔值，表示更改是否成功
- (iii) 一个布尔值，表示程序是否应终止
- (iv) 如果更改失败，包含错误消息的字符串。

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

电脑移动：

- 首先检查所有位置是否已满，
- 然后选择放置 Cross 的位置：
- 注意：没有试图获胜，只是诚实地下棋！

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

从包含所有 i 和 j 值的移动结果的列表中提取成功的移动

