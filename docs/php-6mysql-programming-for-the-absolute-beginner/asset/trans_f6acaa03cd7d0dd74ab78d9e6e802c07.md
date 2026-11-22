

```
<img src = "die[$i].jpg"
     alt = "$i" />
<input type = "checkbox"
     name = "keepit[$i]"
     value = "$die[$i]" />
</div>
```

```
HERE:
    // end for
    print <<< HERE
    <input type = "hidden"
         name = "doNext"
         value = "secondPass" />
    <button type = "submit">
         go
    </button>
    <p>Cash: $cash</p>
    </fieldset>
</form>
```

```
HERE:
    $_SESSION["cash"] = $cash;
} // end firstPass
```

该函数首先打印出一个简单的表单。对于每个骰子，都会生成一个随机整数。骰子图像使用字符串插值打印。请注意，每个骰子下方都有一个复选框。复选框位于名为 keepit 的数组中。每个复选框的值是对应骰子的值。

```
<input type = "checkbox"
     name = "keepit[$i]"
     value = "$die[$i]" />
```

请记住，复选框在 PHP 中具有独特的行为。如果选中了复选框，它会被返回到服务器。如果未选中复选框，它根本不会被发送到服务器。

请注意，我将每个图像和复选框都放入一个 div 中，以便可以用一些巧妙的 CSS 进行格式化，从而保持一切整洁。

我添加了一个包含 doNext 变量的隐藏字段，告诉程序接下来应调用 secondPass。我还添加了提交按钮。

最后，将 $cash 变量存储到会话变量中。

## 会话还是隐藏字段？

该程序有几个持久性元素。keepIt 数组、doNext 变量和 cash 变量都需要在表单的多次传递中重复使用。任何直接来自用户输入的数据（如 keepIt）都必须是表单数据，但 doNext 和 cash 变量可以存储为表单上的隐藏字段，也可以存储为会话变量。这很大程度上是个人偏好的问题。有些程序员对所有内容都使用会话变量，有些则专门使用隐藏字段。大多数人使用两者的组合。在这个特定示例中，我认为每个表单都会指示接下来应该发生什么，因此我将 doNext 值存储在表单中。cash 变量作为会话变量似乎更容易处理，因此我是这样实现的。

## 构建第二次传递输出

第二次传递与第一次类似，但不完全相同。在第二次传递中，会有一个 keepIt 数组。该数组由第一次传递中构建的复选框形成。任何被选中的骰子都会导致 keepIt 数组中有一个值。

如果用户选择保留某个骰子，则会再次使用其原始值。否则，会掷出一个新的随机值。

```
function secondPass(){
global $die;
//get cash from session variable
$cash = $_SESSION['cash'];
//print "cash: $cash <br />";
print <<< HERE
<h2>Second Pass</h2>
<form method = "post"
action = "">
<fieldset>

HERE;
//check to see if keepit exists
// (which happens if any of the checkboxes is checked)
if (filter_has_var(INPUT_POST, "keepit")){
    //pull all values from form
    $FormVals = filter_input_array(INPUT_POST);
    //extract $keepit array (easiest way to handle array input)
    $keepit = $FormVals["keepit"];
    }
for ($i = 0; $i < 5; $i++){
    //if any values are empty, replace them with zero
    if (empty($keepit[$i])){
        $keepit[$i] = 0;
    } // end if
    //print "$i] $keepit[$i] <br />";
    } // end for loop
} else {
    //keepit doesn't exist, so make it with
    //all zero values
    $keepit = array(0, 0, 0, 0, 0);
} // end if
for ($i = 0; $i < 5; $i++){
    //replace the image if the current value
    //of keepit is non-zero
    if ($keepit[$i] == 0)
        $die[$i] = rand(1, 6);
    else {
        $die[$i] = $keepit[$i];
    } // end if
}
print <<< HERE
<div class = "dieImage">
<img src = "die$die[$i].jpg"
    alt = "$i" />
</div>

HERE;

} // end for
print <<< HERE
<input type = "hidden"
 name = "doNext"
 value = "firstPass" />
<button type = "submit">
 go
</button>
</fieldset>
</form>
HERE;
}

} // end secondPass
```

由于 keepIt 是一个数组，我使用了 filter_input_array() 技术从表单中提取数据。请记住，复选框仅在被选中时才会创建变量。如果用户选择不保留任何内容，keepIt 将不存在。在这种情况下，我只是创建一个全为零的新 keepIt 数组。

如果 keepIt 存在，它将仅包含被选中骰子的元素。可以使用 empty() 函数来确定特定变量是否已创建。如果是这种情况，我会创建数组条目并将其设置为零。

```
for ($i = 0; $i < 5; $i++){
 //if any values are empty, replace them with zero
 if (empty($keepIt[$i])){
 $keepIt[$i] = 0;
 } // end if
 //print "$i $keepIt[$i] <br />";
 } // end for loop
```

完成此分析时，我保证会得到一个包含五个元素的 keepIt 数组。如果用户希望在该位置掷出新骰子，它将包含零；如果用户选择保留之前的掷骰结果，它将包含之前掷骰的值。

下一步是，如果需要则掷出新值，如果希望则复制之前的值。一个简单的 if 结构即可完成：

```
for ($i = 0; $i < 5; $i++){
//replace the image if the current value
//of keepIt is non-zero
if ($keepIt[$i] == 0){
$die[$i] = rand(1, 6);
} else {
$die[$i] = $keepIt[$i];
} // end if
print <<< HERE
<div class = "dieImage">
<img src = "die$die[$i].jpg"
alt = "$i" />
</div>
HERE;
} // end for
```

## 创建 evaluate() 函数

evaluate() 函数的目的是检查 $die 数组，看看用户是否达到了值得奖励的模式。同样，我在这里打印整个函数，并在之后展示一些重点。

```
function evaluate(){
global $die;
//set up payoff
$payoff = 0;
//create $numVals
for($i = 1; $i <= 6; $i++){
$numVals[$i] = 0;
} // end for loop
//count the dice
for ($theVal = 1; $theVal <= 6; $theVal++){
for ($dieNum = 0; $dieNum < 5; $dieNum++){
    if ($die[$dieNum] == $theVal){
        $numVals[$theVal]++;
    } // end if
} // end dieNum for loop
} // end theVal for loop
```

```
//print out results
// for ($i = 1; $i <= 6; $i++){
//     print "$i: $numVals[$i]<br />\n";
// } // end for loop
```

```
//count how many pairs, threes, fours, fives
$numPairs = 0;
$numThrees = 0;
$numFours = 0;
$numFives = 0;
```

```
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

```
print "<p>\n";
```

```
//check for two pairs
if ($numPairs == 2){
print "You have two pairs!<br />\n";
$payoff = 1;
} // end if
```

```
//check for three of a kind and full house
if ($numThrees == 1){
if ($numPairs == 1){
//three of a kind and a pair is a full house
print "You have a full house!<br />\n";
$payoff = 5;
} else {
print "You have three of a kind!<br />\n";
$payoff = 2;
} // end 'pair' if
} // end 'three' if
```

```
//check for four of a kind
if ($numFours == 1){
print "You have four of a kind!<br />\n";
$payoff = 5;
} // end if
```

```
//check for five of a kind
if ($numFives == 1){
print "You got five of a kind!<br />\n";
$payoff = 10;
} // end if
```

```
//check for straights
if (($numVals[1] == 1)
&& ($numVals[2] == 1)
&& ($numVals[3] == 1)
&& ($numVals[4] == 1)
&& ($numVals[5] == 1)){
print "You have a straight!<br />\n";
$payoff = 10;
} // end if
```

```
if (($numVals[2] == 1)
&& ($numVals[3] == 1)
&& ($numVals[4] == 1)
&& ($numVals[5] == 1)
&& ($numVals[6] == 1)){
print "You have a straight!<br />\n";
$payoff = 10;
} // end if
```

```
$cash = $_SESSION["cash"];
//print "Cash: $cash<br />\n";
//subtract some money for this roll
$cash -= 2;
print "You bet 2<br />\n";
print "Payoff is $payoff<br />\n";
$cash += $payoff;
print "Cash: $cash<br />\n";
print "</p>\n";

//store cash back to session:
$_SESSION["cash"] = $cash;
} // end evaluate
```

evaluate() 函数的一般策略是每次扣除玩家下注的 $2。（更改此值可以使游戏更容易或更困难。）我创建了一个名为 $numVals 的新数组，用于跟踪每个可能值出现的次数。分析 $numVals 数组比直接查看 $die 数组更容易跟踪各种得分组合。函数的其余部分检查每个可能的得分组合并计算适当的赔付。

## 计算骰子值

在考虑此游戏中的各种得分组合时，了解用户掷出了多少个每个值非常重要。用户会因为对子、三条、四条、五条和顺子（五个连续值）而获得分数。我创建了一个名为 $numVals 的新数组，它有六个元素。$numVals[1] 包含用户掷出的 1 的数量。$numVals[2] 显示 2 的数量，以此类推。

```
for ($theVal = 1; $theVal <= 6; $theVal++){
 for ($dieNum = 0; $dieNum < 5; $dieNum++)
 if ($die[$dieNum] == $theVal)

