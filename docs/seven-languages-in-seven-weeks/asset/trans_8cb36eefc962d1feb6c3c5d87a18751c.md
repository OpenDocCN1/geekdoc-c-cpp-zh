
元组。如果棋盘有效，eight_queens(Board) 就会成功。我们的查询将如下所示：

```
eight_queens([(1, 1), (3, 2), ...]).
```

让我们来看看解决这个谜题需要满足的目标。如果你想在不查看解答的情况下尝试这个游戏，只需看看这些目标。我不会在本章后面之前展示完整的解答。

- 一个棋盘有八个皇后。
- 每个皇后都有一个 1–8 的行和一个 1–8 的列。
- 两个皇后不能共享同一行。
- 两个皇后不能共享同一列。
- 两个皇后不能共享同一对角线（西南到东北）。
- 两个皇后不能共享同一对角线（西北到东南）。

行和列必须是唯一的，但我们在处理对角线时必须更加小心。每个皇后都位于两条对角线上，一条从左下角（西北）延伸到右上角（东南），另一条从左上角延伸到右下角，如第 125 页的图 5“八皇后规则”所示。但这些规则相对容易编码。

我们再次从列表顶部开始。一个棋盘有八个皇后。这意味着我们的列表大小必须为八。这很容易做到。我们可以使用前面在书中见过的 count 谓词，或者直接使用名为 length 的内置 Prolog 谓词。如果 List 有 N 个元素，length(List, N) 就会成功。这一次，我不打算向你展示每个目标的运行情况，而是带你了解解决整个问题所需的目标。那么，第一个目标如下：

```
eight_queens(List) :- length(List, 8).
```

接下来，我们需要确保列表中的每个皇后都是有效的。我们构建一条规则来测试皇后是否有效：

```
valid_queen([Row, Col]) :-
  Range = [1,2,3,4,5,6,7,8],
  member(Row, Range), member(Col, Range).
```

member 谓词的作用正如你所想；它测试成员关系。如果行和列都是 1–8 之间的整数，则皇后有效。接下来，我们将构建一条规则来检查整个棋盘是否由有效皇后组成：

```
valid_board([]).
valid_board([Head|Tail]) :- valid_queen(Head), valid_board(Tail).
```

![](img/3a80436c6ed064d58442279abe2557c6_121_0.png)

### 图 5—八皇后规则

空棋盘是有效的，如果第一个项目是有效皇后且棋盘的其余部分也是有效的，则棋盘有效。

接下来，下一条规则是两个皇后不能共享同一行。为了解决接下来的几个约束，我们需要一点帮助。我们将程序分解成几个部分，以帮助我们描述问题：行、列和对角线是什么？首先是行。我们将构建一个名为 rows(Queens, Rows) 的函数。如果 Rows 是所有皇后的 Row 元素列表，则该函数应为真。

```
rows([], []).
rows([Row, _]|QueensTail, [Row|RowsTail]) :-
    rows(QueensTail, RowsTail).
```

这需要一点想象力，但不多。空列表的 rows 是空列表，如果列表中第一个皇后的 Row 与 Rows 的第一个元素匹配，并且 Queens 的尾部的 rows 是 Rows 的尾部，则 rows(Queens, Rows) 就是 Rows。如果你觉得困惑，可以用几个测试列表来走一遍。幸运的是，columns 的工作方式完全相同，但我们将使用 columns 而不是 rows。

```
cols([], []).
cols([_, Col]|QueensTail, [Col|ColsTail]) :-
    cols(QueensTail, ColsTail).
```

逻辑与 rows 完全相同，但我们匹配皇后元组的第二个元素而不是第一个。

接下来，我们将对对角线编号。编号的最简单方法是进行一些简单的减法和加法。如果北和西为 1，我们将给从西北到东南运行的对角线分配一个值为 Col – Row。这是获取这些对角线的谓词：

```
diags1([], []).
diags1([(Row, Col)|QueensTail], [Diagonal|DiagonalsTail]) :-
    Diagonal is Col - Row,
    diags1(QueensTail, DiagonalsTail).
```

该规则与 rows 和 cols 的工作方式类似，但我们多了一个约束：Diagonal is Col - Row。请注意，这不是统一！它是一个 is 谓词，并将确保解完全基础。最后，我们将像这样获取东南到西北：

```
diags2([], []).
diags2([(Row, Col)|QueensTail], [Diagonal|DiagonalsTail]) :-
    Diagonal is Col + Row,
    diags2(QueensTail, DiagonalsTail).
```

这个公式有点棘手，但试几个值，直到你确信行和列之和相同的皇后实际上在同一条对角线上。现在我们有了帮助描述行、列和对角线的规则，剩下要做的就是确保行、列和对角线都各不相同。

为了让你了解上下文，这里是完整的解决方案。行和列的测试是最后八个子句。

下载 prolog/queens.pl

```
valid_queen([Row, Col]) :-
    Range = [1,2,3,4,5,6,7,8],
    member(Row, Range), member(Col, Range).

valid_board([]).
valid_board([Head|Tail]) :- valid_queen(Head), valid_board(Tail).

rows([], []).
rows([(Row, _)|QueensTail], [Row|RowsTail]) :-
    rows(QueensTail, RowsTail).

cols([], []).
cols([(_, Col)|QueensTail], [Col|ColsTail]) :-
    cols(QueensTail, ColsTail).

diags1([], []).
diags1([(Row, Col)|QueensTail], [Diagonal|DiagonalsTail]) :-
    Diagonal is Col - Row,
    diags1(QueensTail, DiagonalsTail).

diags2([], []).
diags2([(Row, Col)|QueensTail], [Diagonal|DiagonalsTail]) :-
    Diagonal is Col + Row,
    diags2(QueensTail, DiagonalsTail).
```

```
eight_queens(Board) :-
    length(Board, 8),
    valid_board(Board),

    rows(Board, Rows),
    cols(Board, Cols),
    diags1(Board, Diags1),
    diags2(Board, Diags2),

    fd_all_different(Rows),
    fd_all_different(Cols),
    fd_all_different(Diags1),
    fd_all_different(Diags2).
```

此时，你可以运行程序，它会运行……运行……运行。组合实在太多，无法高效筛选。不过，如果你仔细想想，我们知道每一行都有且只有一个皇后。我们可以通过提供如下棋盘来启动解决方案：

```
| ?- eight_queens([(1, A), (2, B), (3, C), (4, D), (5, E), (6, F), (7, G), (8, H)]).
A = 1
B = 5
C = 8
D = 6
E = 3
F = 7
G = 2
H = 4 ?
```

这工作得很好，但程序仍然太费力了。我们可以很容易地消除行选择，并顺便简化 API。这是一个略微优化的版本：

下载 prolog/optimized_queens.pl

```
valid_queen([Row, Col]) :- member(Col, [1,2,3,4,5,6,7,8]).
valid_board([]).
valid_board([Head|Tail]) :- valid_queen(Head), valid_board(Tail).

cols([], []).
cols([(_ , Col)|QueensTail], [Col|ColsTail]) :-
    cols(QueensTail, ColsTail).

diags1([], []).
diags1([(Row, Col)|QueensTail], [Diagonal|DiagonalsTail]) :-
    Diagonal is Col - Row,
    diags1(QueensTail, DiagonalsTail).
```

```
diags2([], []).
diags2([(Row, Col)|QueensTail], [Diagonal|DiagonalsTail]) :-
    Diagonal is Col + Row,
    diags2(QueensTail, DiagonalsTail).

eight_queens(Board) :-
    Board = [(1, _), (2, _), (3, _), (4, _), (5, _), (6, _), (7, _), (8, _)],
    valid_board(Board),

    cols(Board, Cols),
    diags1(Board, Diags1),
    diags2(Board, Diags2),
    fd_all_different(Cols),
    fd_all_different(Diags1),
    fd_all_different(Diags2).
```

从哲学上讲，我们做了一项重大更改。我们将 Board 与 (1, _), (2, _), (3, _), (4, _), (5, _), (6, _), (7, _), (8, _) 匹配，以显著减少总排列数。我们还删除了所有与行相关的规则，结果显而易见。在我那台古老的 MacBook 上，所有解在三分钟内即可计算出来。

再一次，最终结果非常令人满意。我们几乎没有内置任何关于解集的知识。我们只是描述了游戏规则，并应用了一点逻辑来稍微加快速度。如果遇到合适的问题，我可能会真正迷上 Prolog。

## 第 3 天我们学到了什么

今天，你将一些我们在 Prolog 中使用过的想法组合起来，解决了一些经典谜题。基于约束的问题与经典工业应用有许多相同的特点。列出约束，然后算出解决方案。我们绝不会想到以命令式方式进行 SQL 九表连接，但以这种方式解决逻辑问题，我们却毫不在意。

我们从数独谜题开始。Prolog 的解决方案非常简单。我们将十六个变量映射到行、列和方块上。然后，我们描述了游戏规则，强制每行、每列和每个方块都唯一。Prolog 然后有条不紊地处理可能性，快速得出解决方案。我们使用通配符和变量来构建直观的 API，但对解题技巧没有提供任何帮助。

接下来，我们使用 Prolog 解决了八皇后谜题。再一次，我们编码了游戏规则，并让 Prolog 得出解决方案。这个经典问题计算量很大，有 92 个可能的解，但即使是我们的简单方法也能在几分钟内解决它。
