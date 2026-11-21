

/*
knapsackDecision(Pantry, Capacity, Goal, Knapsack)
takes a list Pantry of food terms, a positive number
Capacity, and a positive number Goal. We unify
Knapsack with a subsequence of Pantry representing
a knapsack with total calories >= Goal, subject to
the constraint that the total weight is <= Capacity.
*/
knapsackDecision(Pantry, Capacity, Goal, Knapsack) :-
    subseq(Knapsack, Pantry),
    weight(Knapsack, Weight),
    Weight =< Capacity,
    calories(Knapsack, Calories),
    Calories >= Goal.

该谓词不一定能找到最优解——稍后会详细说明——但它确实能说明是否存在满足或超过目标的解，并且能找到这样的解。这个测试询问是否存在至少 10,000 卡路里的解：

```
?- knapsackDecision(
    [food(bread,4,9200),
     food(pasta,2,4600),
     food(peanutButter,1,6700),
     food(babyFood,3,6900)],
    4,
    10000,
    X).
X = [food(pasta, 2, 4600), food(peanutButter, 1, 6700)] .
```

它找到了具有该属性的解。要真正找到卡路里数量最大的背包稍微困难一些。让我们使用另一个预定义的 Prolog 谓词：findall。

findall 谓词接受三个参数：findall(X, Goal, L)。Goal 是一个目标项，findall 找到证明该目标的所有方式。该谓词将 L 统一为一个项列表，每种证明 Goal 的方式对应一个项。列表 L 中的项是参数 X 的实例；对于使 Goal 的可证明实例成立的每个替换，将相同的替换应用于 X，并将生成的 X 实例添加到列表 L 中。例如，如果 X 是一个常量，findall 只是收集一个 X 列表，其长度等于 Goal 的解的数量：

```
?- findall(1,subseq(_,[1,2]),L).
L = [1, 1, 1, 1].
```

这表明 `subseq(_, [1, 2])` 有四个解，但没有说明它们是什么。要收集目标的所有可证明实例，请让 `findall` 的第一个和第二个参数相同：

```
?- findall(subseq(X, [1, 2]), subseq(X, [1, 2]), L).
L = [subseq([1, 2], [1, 2]), subseq([1], [1, 2]),
     subseq([2], [1, 2]), subseq([], [1, 2])].
```

要收集所有可以证明 `subseq(X, [1, 2])` 的 X——即收集 `[1, 2]` 的所有子序列——请让 `findall` 的第一个参数只是目标项中的那个变量：

```
?- findall(X, subseq(X, [1, 2]), L).
L = [[1, 2], [1], [2], []].
```

这可能是使用 `findall` 最常见的方式：第一个参数是一个变量，第二个参数是包含该变量的目标，最后一个参数收集在成功证明目标时遇到的该变量的所有实例化列表。

现在回到背包问题。策略是使用 `findall` 收集所有合法的背包安排（即容量在背包限制内的安排）到列表中，然后选择卡路里数量最多的一个。首先，必须定义一个谓词来描述什么是合法的背包：食品储藏室的一个子序列，且总重量在背包容量内。

```
/* legalKnapsack(Pantry, Capacity, Knapsack) takes a list
Pantry of food terms and a positive number Capacity.
We unify Knapsack with a subsequence of Pantry whose
total weight is =< Capacity.
*/
legalKnapsack(Pantry, Capacity, Knapsack) :-
    subseq(Knapsack, Pantry),
    weight(Knapsack, W),
    W =< Capacity.
```

接下来需要一种方法来找到背包列表中总卡路里数最大的条目。这里有一个谓词 `maxCalories`，它使用辅助谓词 `maxC` 通过尾调用来查找该元素：

```
/* maxCalories(List,Result) takes a List of lists of food terms. We unify Result with an element from the list that maximizes the total calories. We use a helper predicate maxC that takes four parameters: the remaining list of lists of food terms, the best list of food terms seen so far, its total calories, and the result.
*/

maxC([], Sofar, _, Sofar).
maxC([First | Rest], _, MC, Result) :-
    calories(First, FirstC),
    MC =< FirstC,
    maxC(Rest, First, FirstC, Result).
maxC([First | Rest], Sofar, MC, Result) :-
    calories(First, FirstC),
    MC > FirstC,
    maxC(Rest, Sofar, MC, Result).

maxCalories([First | Rest], Result) :-
    calories(First, FirstC),
    maxC(Rest, First, FirstC, Result).
```

现在解决背包优化问题的方法是找到所有合法的背包，然后选择总卡路里数最大的一个。

/* knapsackOptimization(Pantry,Capacity,Knapsack) takes a list Pantry of food items and a positive integer Capacity. We unify Knapsack with a subsequence of Pantry representing a knapsack with maximum total calories, subject to the constraint that the total weight is <= Capacity. */

```
knapsackOptimization(Pantry,Capacity,Knapsack) :- findall(K,legalKnapsack(Pantry,Capacity,K),L), maxCalories(L,Knapsack).
```

下面是 knapsackOptimization 的演示：

```
?- knapsackOptimization( [food(bread,4,9200), food(pasta,2,4600), food(peanutButter,1,6700), food(babyFood,3,6900)], 4, Knapsack). Knapsack = [food(peanutButter, 1, 6700), food(babyFood, 3, 6900)] .
```

## 八皇后问题

八皇后问题与国际象棋游戏有关。但不用担心，你不需要是国际象棋玩家也能理解它。你只需了解关于该游戏的一些简单事实即可。

国际象棋在棋盘上进行，棋盘是一个 8×8 的网格。不同的棋子可以以不同的方式在这个棋盘的格子之间移动，但这个问题只使用一种棋子，即皇后。皇后可以在垂直、水平或对角线方向移动任意数量的格子。当两个皇后位于同一行、同一列或同一条对角线上时，它们就互相 _将军_，因为它们可以移动到对方的格子上。

这就是你需要的所有背景信息。八皇后问题是这样的：如何在空棋盘上放置八个皇后，使得没有任何皇后将另一个皇后将军？

要用 Prolog 解决这个问题，你首先需要一种方法来使用术语表示棋盘上皇后的配置。如果棋盘的行和列从 1 编号到 8，那么棋盘上的每个皇后都可以用其两个坐标来表示。可以使用一个新的复合术语来做到这一点，例如 `queen(2, 5)` 表示第 2 列、第 5 行的一个皇后。如果使用更紧凑的表示法，会更易读（也更不容易出错）。棋盘上只有皇后——没有 `king(2, 5)` 或 `pawn(2, 5)`——所以真正需要的只是坐标本身。第 2 列、第 5 行的皇后可以仅用术语 `2/5` 表示。当然，这些术语永远不会被数值求值；`/` 不被用作可求值的谓词，而只是作为构建术语的一个方便构造函数。每个皇后都将由这种 `x/y` 形式的术语表示，棋盘上皇后的配置将由它们的列表表示。例如，列表 [2/5, 3/7, 7/6, 1/1] 表示以下配置：

![](img/59c71329d91531d37012d04b9ebf1704_505_0.png)

在这个配置中，2/5 和 6/1 互相将军。

使用这种表示法，很容易判断皇后 X/Y 是否将另一个皇后 X1/Y1 将军。显然，如果它们在同一列（X=:=X1）或同一行（Y=:=Y1），答案就是肯定的。如果它们在同一条对角线上，例如上面示例中的 2/5 和 6/1，那么它们的水平距离必须等于垂直距离。这可以在 Prolog 中表示为 abs(Y1-Y) =:= abs(X1-X)。将使用以下谓词 nocheck(X/Y,List)。当且仅当给定的皇后 X/Y 没有将 List 中的任何皇后将军时，它才会成功。

```
/*
nocheck(X/Y,L) takes a queen X/Y and a list
of queens. We succeeded if and only if the X/Y
queen holds none of the others in check.
*/
nocheck(_, []).
nocheck(X/Y, [X1/Y1 | Rest]) :-
    X =\= X1,
    Y =\= Y1,
    abs(Y1-Y) =:= abs(X1-X),
    nocheck(X/Y, Rest).
```

现在，棋盘上皇后的合法放置是指所有皇后都在范围内（坐标在 1 到 8 之间）且没有皇后将军任何其他皇后。

```
/*
legal(L) succeeds if L is a legal placement of
queens: all coordinates in range and no queen
in check.
*/
legal([]).
legal([X/Y | Rest]) :-
    legal(Rest),
    member(X, [1,2,3,4,5,6,7,8]),
    member(Y, [1,2,3,4,5,6,7,8]),
    nocheck(X/Y, Rest).
```

该谓词可以与任何实例化模式一起使用——这意味着已经写好了足够的代码来解决八皇后问题。形式为 legal(X) 的目标项可以找到皇后的所有合法放置：

```
?- legal(X) .
X = [1/1] ;
X = [1/2] ;
X = [1/3] ;
```

