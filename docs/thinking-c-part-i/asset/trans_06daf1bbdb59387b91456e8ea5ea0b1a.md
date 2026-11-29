

| centerLeftOccupied | centerCenterOccupied | centerRightOccupied |
|---|---|---|
| 0 | 0 | 0 |

该单元格未被占用，因此该移动是有效的。

```
badMove = false;
while (true) // loop until the player enters a correct cell selection
  if ((playersMove == 0) || (playersMove > 9)) badMove = true;
  if ((playersMove == 1) && topLeftOccupied == 1) badMove = true;
  if ((playersMove == 2) && topCenterOccupied == 1) badMove = true;
  if ((playersMove == 3) && topRightOccupied == 1) badMove = true;
  if ((playersMove == 4) && centerLeftOccupied == 1) badMove = true;
  if ((playersMove == 5) && centerCenterOccupied == 1) badMove = true;
  if ((playersMove == 6) && centerRightOccupied == 1) badMove = true;
  if ((playersMove == 7) && bottomLeftOccupied == 1) badMove = true;
  if ((playersMove == 8) && bottomCenterOccupied == 1) badMove = true;
  if ((playersMove == 9) && bottomRightOccupied == 1) badMove = true;
```

// 在验证循环顶部，badMove 被设置为 false。

| isPlayerWinner | isOpponentWinner | isTie | playersMove | opponentsMove | badMove |
|---|---|---|---|---|---|
| false | false | false | 5 | 0 | false |

// badMove 未被设置——因此该移动是有效的，我们退出循环。

```
if (badMove)
{
  cout << "The move you make is not valid" << endl;
  cout << "Please choose another move: ";
  cin >> playersMove;
  badMove = false;
  continue;
}
badMove = false;
break;
} while (...)
```

// 将玩家选择的单元格设置为由玩家占用
if (playersMove == 1) topLeftOccupied = 1;
if (playersMove == 2) topCenterOccupied = 1;
if (playersMove == 3) topRightOccupied = 1;
if (playersMove == 4) centerLeftOccupied = 1;
if (playersMove == 5) centerCenterOccupied = 1;
if (playersMove == 6) centerRightOccupied = 1;
if (playersMove == 7) bottomLeftOccupied = 1;
if (playersMove == 8) bottomCenterOccupied = 1;
if (playersMove == 9) bottomRightOccupied = 1;

// 由于移动有效，我们设置跟踪单元格状态的变量，将其设置为
// 1 以表示该单元格被 x 占用。

| centerLeftOccupied | centerCenterOccupied | centerRightOccupied |
|---|---|---|
| 1 | 1 | 0 |

// 一旦移动被记录，我们输出更新后的游戏板版本
// 带有新标记。这通过以下 if 语句实现。
// if 语句放置标记

```
topLeftSymbol = ' ';
if (topLeftOccupied == 1) topLeftSymbol = 'X';
else if (topLeftOccupied == -1) topLeftSymbol = 'O';

topCenterSymbol = ' ';
if (topCenterOccupied == 1) topCenterSymbol = 'X';
else if (topCenterOccupied == -1) topCenterSymbol = 'O';

topRightSymbol = ' ';
if (topRightOccupied == 1) topRightSymbol = 'X';
else if (topRightOccupied == -1) topRightSymbol = 'O';

centerLeftSymbol = ' ';
if (centerLeftOccupied == 1) centerLeftSymbol = 'X';
else if (centerLeftOccupied == -1) centerLeftSymbol = 'O';

centerCenterSymbol = ' ';
if (centerCenterOccupied == 1) centerCenterSymbol = 'X';
else if (centerCenterOccupied == -1) centerCenterSymbol = 'O';

centerRightSymbol = ' ';
if (centerRightOccupied == 1) centerRightSymbol = 'X';
else if (centerRightOccupied == -1) centerRightSymbol = 'O';

bottomLeftSymbol = ' ';
if (bottomLeftOccupied == 1) bottomLeftSymbol = 'X';
else if (bottomLeftOccupied == -1) bottomLeftSymbol = 'O';

bottomCenterSymbol = ' ';
if (bottomCenterOccupied == 1) bottomCenterSymbol = 'X';
else if (bottomCenterOccupied == -1) bottomCenterSymbol = 'O';

bottomRightSymbol = ' ';
if (bottomRightOccupied == 1) bottomRightSymbol = 'X';
else if (bottomRightOccupied == -1) bottomRightSymbol = 'O';
```

```
bottomLeftSymbol = ' ';
if (bottomLeftOccupied == 1) bottomLeftSymbol = 'X';
else if (bottomLeftOccupied == -1) bottomLeftSymbol = 'O';
bottomCenterSymbol = ' ';
if (bottomCenterOccupied == 1) bottomCenterSymbol = 'X';
else if (bottomCenterOccupied == -1) bottomCenterSymbol = 'O';
bottomRightSymbol = ' ';
if (bottomRightOccupied == 1) bottomRightSymbol = 'X';
else if (bottomRightOccupied == -1) bottomRightSymbol = 'O';
```

cout 语句集输出更新后的游戏板的打印版本。

```
cout << endl << endl;
cout << " " << topLeftSymbol << " | " << topCenterSymbol << " | " << topRightSymbol << endl;
cout << "-----------" << endl;
cout << " " << centerLeftSymbol << " | " << centerCenterSymbol << " | " << centerRightSymbol << endl;
cout << "-----------" << endl;
cout << " " << bottomLeftSymbol << " | " << bottomCenterSymbol << " | " << bottomRightSymbol << endl;
cout << endl << endl;
```

更新后的板显示如下。

![](img/e9fd533c0546735e7c902de7b7a8f521_100_0.png)

移动完成后，我们检查玩家是否获胜。一系列 if 语句检查某一行是否包含玩家的标记，某一列是否包含玩家的标记，或某条对角线是否包含玩家的标记。

```
isPlayerWinner = false;
stale = false;

// Look for a row of occupied cells
if ((topLeftOccupied == 1 && topCenterOccupied == 1 && topRightOccupied == 1)) isPlayerWinner = true;
if ((centerLeftOccupied == 1 && centerCenterOccupied == 1 && centerRightOccupied == 1)) isPlayerWinner = true;
if ((bottomLeftOccupied == 1 && bottomCenterOccupied == 1 && bottomRightOccupied == 1)) isPlayerWinner = true;

// Look for a column of occupied cells
if ((topLeftOccupied == 1 && centerLeftOccupied == 1 && bottomLeftOccupied == 1)) isPlayerWinner = true;
if ((topCenterOccupied == 1 && centerCenterOccupied == 1 && bottomCenterOccupied == 1)) isPlayerWinner = true;
if ((topRightOccupied == 1 && centerRightOccupied == 1 && bottomRightOccupied == 1)) isPlayerWinner = true;

// Look for a diagonal of occupied cells
if ((topLeftOccupied == 1 && centerCenterOccupied == 1 && bottomRightOccupied == 1)) isPlayerWinner = true;
if ((topRightOccupied == 1 && centerCenterOccupied == 1 && bottomLeftOccupied == 1)) isPlayerWinner = true;

// if (isPlayerWinner) continue; // the play loop is now finished
```

这些 if 语句都不为真，因此目前尚无获胜者。

下一步是让对手进行移动。此版本程序中的对手是计算机。计算机使用的策略很简单。对手移动到第一个未被占用的单元格。

在下一系列 if 语句中，检查每个单元格是否被占用。第一个未被占用的单元格被选为对手将要移动的单元格。

```
opponentsMove = 0;

if (topLeftOccupied == 0)
{
    topLeftOccupied = -1;
    opponentsMove = 1;
}
else if (topCenterOccupied == 0)
{
    topCenterOccupied = -1;
    opponentsMove = 2;
}
else if (topRightOccupied == 0)
{
    topRightOccupied = -1;
    opponentsMove = 3;
}
else if (centerLeftOccupied == 0)
{
    centerLeftOccupied = -1;
    opponentsMove = 4;
}
else if (centerCenterOccupied == 0)
{
    centerCenterOccupied = -1;
    opponentsMove = 5;
}
else if (centerRightOccupied == 0)
{
    centerRightOccupied = -1;
    opponentsMove = 6;
}
else if (bottomLeftOccupied == 0)
{
    bottomLeftOccupied = -1;
    opponentsMove = 7;
}
else if (bottomCenterOccupied == 0)
{
    bottomCenterOccupied = -1;
    opponentsMove = 8;
}
else if (bottomRightOccupied == 0)
{
    bottomRightOccupied = -1;
    opponentsMove = 9;
}
```

在此例中，第一个未被占用的单元格是单元格 #1。一旦选择单元格，我们就显示带有对手移动的更新后的游戏板。

```
topLeftSymbol = ' ';
if (topLeftOccupied == 1) topLeftSymbol = 'X';
else if (topLeftOccupied == -1) topLeftSymbol = 'O';
topCenterSymbol = ' ';
if (topCenterOccupied == 1) topCenterSymbol = 'X';
else if (topCenterOccupied == -1) topCenterSymbol = 'O';
topRightSymbol = ' ';
if (topRightOccupied == 1) topRightSymbol = 'X';
else if (topRightOccupied == -1) topRightSymbol = 'O';
centerLeftSymbol = ' ';
if (centerLeftOccupied == 1) centerLeftSymbol = 'X';
else if (centerLeftOccupied == -1) centerLeftSymbol = 'O';
centerCenterSymbol = ' ';
if (centerCenterOccupied == 1) centerCenterSymbol = 'X';
else if (centerCenterOccupied == -1) centerCenterSymbol = 'O';
centerRightSymbol = ' ';
if (centerRightOccupied == 1) centerRightSymbol = 'X';
else if (centerRightOccupied == -1) centerRightSymbol = 'O';
bottomLeftSymbol = ' ';
if (bottomLeftOccupied == 1) bottomLeftSymbol = 'X';
else if (bottomLeftOccupied == -1) bottomLeftSymbol = 'O';
bottomCenterSymbol = ' ';
if (bottomCenterOccupied == 1) bottomCenterSymbol = 'X';
else if (bottomCenterOccupied == -1) bottomCenterSymbol = 'O';
bottomRightSymbol = ' ';
if (bottomRightOccupied == 1) bottomRightSymbol = 'X';
else if (bottomRightOccupied == -1) bottomRightSymbol = 'O';
cout << endl << endl;
cout << " " << topLeftSymbol << " | " << topCenterSymbol << " | " << topRightSymbol << endl;
cout << "-----------" << endl;
cout << " " << centerLeftSymbol << " | " << centerCenterSymbol << " | " << centerRightSymbol << endl;
cout << "-----------" << endl;
cout << " " << bottomLeftSymbol << " | " << bottomCenterSymbol << " | " << bottomRightSymbol << endl;
cout << endl << endl;
```

```
O |   |
-----------
   | X |
-----------
   |   |
```

让我们快进到玩家选择获胜移动的那一点。以下是玩家可以获胜时的游戏板配置。现在是玩家的回合。

```
O | X | O
-----------
   | X |
-----------
   |   |
```

