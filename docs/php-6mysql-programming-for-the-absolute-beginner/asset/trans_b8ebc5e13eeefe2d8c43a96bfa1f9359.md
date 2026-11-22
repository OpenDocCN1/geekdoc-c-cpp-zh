

```
$numVals[$theVal]++;
} // end if
} // end dieNum for loop
} // end theVal for loop
```

```
//print out results
// for ($i = 1; $i <= 6; $i++){
// print "$i: $numVals[$i]<br />\n";
// } // end for loop
```

要构建 $numVals 数组，我使用 for 循环遍历每个可能的值（1 到 6）。我又使用了一个 for 循环来查看每个骰子，并确定它是否显示了相应的值。（换句话说，我在外层循环的第一次遍历中检查 1，然后是 2，然后是 3，依此类推。）如果找到了当前值，我就适当地递增 $numVals[$theVal]。

注意此段末尾被注释掉的几行。如果 $numVals 数组未按预期工作，继续编写计分代码也就没有意义了，因此我加入了一个快速测试，用来显示程序找到了多少个每个值。这样可以确保我在添加功能之前，程序能正常工作。

定期检查自己的工作，确保一切按预期运行，这是明智之举。当我确认一切正常后，我在每行前面加上注释，暂时关闭调试代码。这样做会移除代码，但如果出了问题，我需要再次查看 $numVals 数组时，代码仍然存在。

## 统计对子、两张、三张、四张和五张

$numVals 数组包含了我需要的大部分信息，但格式不太对。用户会因为对子以及三张、四张和五张同点数而获得奖金。

要检查这些条件，我使用了一些其他变量和另一个循环来查看 $numVals。

```
//count how many pairs, threes, fours, fives
$numPairs = 0;
$numThrees = 0;
$numFours = 0;
$numFives = 0;

for ($i = 1; $i <= 6; $i++){
switch ($numVals[$i]){
case 2:
$numPairs++;
break;
case 3:
    $numThrees++;
    break;
case 4:
    $numFours++;
    break;
case 5:
    $numFives++;
    break;
} // end switch
} // end for loop
```

首先，我创建了变量来跟踪对子以及三张、四张和五张同点数。我将所有这些变量初始化为 0。然后，我遍历 $numVals 数组，查看每个值出现了多少次。例如，如果用户掷出 1、1、5、5、5，则 $numVals[1] 等于 2，$numVals[5] 等于 3。

switch 语句执行后，$numPairs 等于 1，$numThrees 等于 1。所有其他 $num 变量仍然包含 0。创建这些变量可以轻松确定发生了哪些计分情况（如果有的话）。

## 查找两对

设置计分变量的所有工作都得到了回报，因为现在很容易确定何时发生了计分条件。我会奖励用户 1 美元（两对），而一对则没有奖金。如果 $numPairs 的值为 2，则表示用户得到了两对；$payoff 变量被赋值为 1。

```
//check for two pairs
if ($numPairs == 2){
    print "You have two pairs!<br />\n";
    $payoff = 1;
} // end if
```

当然，你可以随意修改奖金。目前，这个游戏有点慷慨，但这对用户来说很有趣（遗憾的是，这不是真钱）。

## 查找三张同点数和葫芦

我将三张同点数和葫芦（即三张同点数加一对）的检查合并在一起。代码首先通过查看 $numThrees 来检查三张同点数。如果用户有三张同点数，它会接着检查是否有一对。如果这两个条件都成立，则是葫芦，用户会得到相应的奖励。如果没有一对，用户只能得到三张同点数的微薄奖励。

```php
//check for three of a kind and full house
if ($numThrees == 1){
    if ($numPairs == 1){
        //three of a kind and a pair is a full house
        print "You have a full house!<br />\n";
        $payout = 5;
    } else {
        print "You have three of a kind!<br />\n";
        $payout = 2;
    } // end 'pair' if
} // end 'three' if
```

## 检查四张同点数和五张同点数

检查四张和五张同点数非常简单。只需查看相应的变量即可。

```php
//check for four of a kind
if ($numFours == 1){
    print "You have four of a kind!<br />\n";
    $payout = 5;
} // end if

//check for five of a kind
if ($numFives == 1){
    print "You got five of a kind!<br />\n";
    $payout = 10;
} // end if
```

## 检查顺子

顺子检查稍微棘手一些，因为有两种可能。玩家可能拥有 1-5 或 2-6 的点数。为了检查这些情况，我使用了两个复合条件。复合条件是由多个普通条件通过特殊逻辑运算符组合而成的。请查看顺子检查代码，看一个示例：

```php
//check for straights
if (($numVals[1] == 1)
    && ($numVals[2] == 1)
    && ($numVals[3] == 1)
    && ($numVals[4] == 1)
    && ($numVals[5] == 1))
print "You have a straight!<br />\n";
$payoff = 10;
) // end if

if (($numVals[2] == 1)
&& ($numVals[3] == 1)
&& ($numVals[4] == 1)
&& ($numVals[5] == 1)
&& ($numVals[6] == 1)){
print "You have a straight!<br />\n";
$payoff = 10;
}
```

注意每个 if 语句都有一个由多个子条件通过 && 运算符连接而成的条件吗？&& 运算符称为布尔与运算符。你可以将其读作 and。只有当所有子条件都为真时，条件才会被评估为 TRUE。

## 结算

evaluate() 代码的最后部分执行一些基本的清理工作：

```php
$cash = $_SESSION["cash"];
//print "Cash: $cash<br />\n";
//subtract some money for this roll
$cash -= 2;
print "You bet 2<br />\n";
print "Payoff is $payoff<br />\n";
$cash += $payoff;
print "Cash: $cash<br />\n";
print "</p> \n";
```

```
//store cash back to session:
$_SESSION["cash"] = $cash;
} // end evaluate
```

第一项任务是从会话中检索 $cash 变量。然后，我为当前赌注扣除两美元，再加上此函数中之前计算的奖金。我将新余额报告给用户，并将新的现金余额存回会话，以便下一轮可用。

## 总结

作为程序员，你正在完成基础训练，为自己的技巧包添加基本的循环行为。你的程序可以根据你设定的条件进行重复。你知道如何构建向前、向后以及跳过值的 `for` 循环。你也知道如何创建 `while` 循环。你知道创建良好循环的指导原则，以及如何手动和使用 `array()` 指令来形成数组。使用循环遍历数组的所有元素是可行的，你的程序可以通过将持久变量存储在输出页面的表单字段中，以及使用会话变量来跟踪持久变量。你将所有这些技能结合起来，构建了一个有趣的游戏。在第 5 章中，你将通过构建更强大的数组和使用专门的循环结构，扩展处理数组和循环的能力。

## 挑战

- 1. 以某种方式修改扑克骰子游戏。添加你自己的图形或背景，修改奖金，或添加一条新规则。
- 2. 编写经典的“我在想一个数字”游戏。让计算机随机生成一个数字，并让用户猜测它的值。告诉用户他猜得太高、太低还是正确。当他猜对时，告诉他用了多少轮。不需要数组，但你需要使用隐藏字段或会话变量来保留持久数据。
- 3. 编写“我在想一个数字”的逆向版本。这次由用户生成 1 到 100 之间的随机整数，计算机来猜这个数字。每轮让用户从“太高”、“太低”或“正确”中选择。你的算法应该能在七轮或更少次数内猜出数字。
- 4. 编写一个程序，发一手随机扑克牌。使用网上众多免费卡牌图片集之一。你的程序不需要对牌型进行评分。它只需要发出五张随机牌。使用数组来处理牌组。
- 5. 增强第四题的程序，使其能够对牌型进行评级。你的评级机制将类似于扑克骰子游戏中使用的机制，但你需要考虑花色。

