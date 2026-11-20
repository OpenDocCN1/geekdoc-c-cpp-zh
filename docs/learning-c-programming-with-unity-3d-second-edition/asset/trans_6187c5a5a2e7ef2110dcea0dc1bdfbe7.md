

在上文中，1 == 1 的值返回 true。在将其赋值给 not_a_isNot_b 之前，! 被应用于 true，导致 not_a_isNot_b 被设置为 false。这也可以应用于任何其他值。

```
bool not_a_isNot_b;
int a = 1;/* 1 != 1 is false     */
int b = 1;/*     */
not_a_isNot_b = !(a != b);
/* @1        ↑ false   */
/* *********************/
/* ● not false         */
/* ● true is assigned  */
Debug.Log("not_a_isNot_b:" + not_a_isNot_b);
// not_a_isNot_b:true
```

1 is not 1 的逻辑评估为 false，然后应用 not，因此 false 变为 true。将 not ! 运算符应用于不等运算会使语句难以阅读。简化运算符的使用方式和时机很重要。能使用的运算符越少越好。

### 4.1.1.4 大于和小于运算符

为了进一步增强比较功能，我们可以使用 > 和 < 运算符。这些是大于和小于运算符。该运算符比较值。在语句 (3 > 0) 中，我们询问 3 是否大于 0，其评估结果为 true。

```
/* this compares the values of numbers */
/* -5 -4 -3 -2 -1 ±0 +1 +2 +3 +4 +5   */
/* ********************************   */
/*                                  3   */
bool greaterThan = (3 > 0);
Debug.Log("greaterThan:" + greaterThan);
// greaterThan:true
```

运算符周围的顺序很重要，其评估结果符合预期。如果你颠倒顺序，询问 (0 > 3) 零是否大于 3，则结果为 false。

```
/* this compares the values of numbers */
/* -5 -4 -3 -2 -1 ±0 +1 +2 +3 +4 +5   */
/* ********************************   */
/*                                  0   */
bool greaterThan = (0 > 3);
Debug.Log("greaterThan:" + greaterThan);
// greaterThan:false
```

这可以像之前的 == 操作一样，由 ! not 运算符修改。它对操作做了与之前相同的事情。

```
bool greaterThan = !(0 > 3);
/*     ! not operator     */
Debug.Log("greaterThan: " + greaterThan);
// greaterThan:true
```

相比之下，我们也可以使用 < 运算符来查看左操作数是否小于右操作数。

```
bool lessThan = (0 < 3);
Debug.Log("lessThan: " + lessThan);
// lessThan:true
```

与大于运算符一样，小于运算符的工作方式相同，即比较左值和右值。可能不太预期的是，当值相同时。

```
/* -5 -4 -3 -2 -1 ±0 +1 +2 +3 +4 +5     */
/*|----------------|----|----|----|----|*/
/*             3 vs 3 ?                 */
bool lessThan = (3 < 3);
Debug.Log("lessThan: " + lessThan);
// lessThan:false
bool greaterThan = (3 > 3);
Debug.Log("greaterThan: " + greaterThan);
// greaterThan:false
```

(3 < 3) 和 (3 > 3) 都为 false。评估结果仅在比较时检查值是否大于或小于。如果值相等，则操作的值为 false。要检查大于或等于，或小于或等于，我们使用 >= 和 <= 运算符。

```
bool lessThanOrEqual = (3 <= 3);
Debug.Log("lessThanOrEqual:" + lessThanOrEqual);
// lessThanOrEqual:true
bool greaterThanOrEqual = (3 >= 3);
Debug.Log("greaterThanOrEqual:" + greaterThanOrEqual);
// greaterThanOrEqual:true
```

将 < 和 > 改为 <= 和 >=，对 3 与 3 的相同检查将返回 true，因为值评估为相等。< 和 >= 运算符将 > 或 < 与 == 运算符组合成一个运算符。还有运算符可以实现进一步的逻辑组合。

### 4.1.1.5 逻辑与和或运算符

当我们使用 <= 和 >= 运算符时，我们是在询问是否小于或等于。这是使用 < || == 的缩写，其中 || 是逻辑 "or" 运算符。这也可以读作 "double bar"，但 "or operator" 更可取。

```
bool lessThanOrEqual = (3 < 3 || 3 == 3);
Debug.Log("lessThanOrEqual:" + lessThanOrEqual);
// lessThanOrEqual:true
bool greaterThanOrEqual = (3 > 3 || 3 == 3);
Debug.Log("greaterThanOrEqual:" + greaterThanOrEqual);
// greaterThanOrEqual:true
```

如果任何一个操作数返回 true，逻辑运算符就返回 true。上面显示左侧 3 > 3 为 false，但 3 == 3 为 true。lessThanOrEqual 的赋值为 true，因为 || 运算符右侧为 true。如果我们使用 true false 语句的组合，这会更清晰。

```
/* logical || or operator */
bool logicalOr = (false || true);
Debug.Log("logicalOr:" + logicalOr);
// logicalOr:true
bool logicalOrs = (false || false || false || true);
Debug.Log("logicalOrs:" + logicalOrs);
// logicalOr:true
bool oneFalse = (false || true || true || true);
Debug.Log("oneFalse:" + oneFalse);
// oneFalse:True
```

逻辑或的评估要求语句中至少有一个 true 值才能返回 true 评估。在所示的第二个语句中，你可以看到四个不同的值，只有最右边的一个是 true，但 logicalOrs 的值被赋为 true。在语句中可以使用任意数量的 || 运算符。

```
/* logical && and operator */
bool falseTrue = (false && true);
Debug.Log("falseTrue:" + falseTrue);
// falseTrue:False
bool falseFalse = (false && false);
Debug.Log("falseFalse:" + falseFalse);
// falseFalse:False
bool trueTrue = (true && true);
Debug.Log("trueTrue:" + trueTrue);
// trueTrue:True
bool notTrueEnough = (false && true && true && true);
Debug.Log("notTrueEnough:" + notTrueEnough);
// notTrueEnough:False
```

逻辑 && 与运算符要求语句中的所有值都为 true 才能返回 true。如果语句中任何一个值为 false，则最终评估为 false。在实践中，使用逻辑运算符通常是为了比较一组值。

```
/* this compares the values of numbers */
/* -5 -4 -3 -2 -1 0 +1 +2 +3 +4 +5 */
/*                                      */
/*                                      */
/*             -3 < x     x < 3         */
/*             -3 < x     x < 3         */
int x = -5;
while(x < 5)
{
    bool inRange = (-3 < x && x < 3);
    Debug.Log(x + " inRange:" + inRange);
    x++;
}
/* -5 inRange:False
 * -4 inRange:False
 * -3 inRange:False
 * -2 inRange:True
 * -1 inRange:True
 *  0 inRange:True
 *  1 inRange:True
 *  2 inRange:True
 *  3 inRange:False
 *  4 inRange:False
 */
```

使用类似 "-3 is less than x and x is less than 3" 的语句，我们可以创建一个从 -2 到 2 的范围来返回 true，而其他所有数字返回 false。while 循环也使用 < 运算符来控制语句的终止。我们将在下一章更详细地介绍循环语句。无论如何，对值的检查方式没有限制。

```
bool ranges = (x < 3 && -3 < x) &&
              (x > -3 && 3 > x) &&
              (x > -3 && x < 3) &&
              (x < 3 && x > -3);
```

上述语句返回与之前形式相同的值。范围稍微难以阅读一些，但结果相同。检查 -2 到 2 之间范围的每种变体都作为 True。

### 4.1.1.6 If 和分支

布尔值允许函数基于 true false 条件做出决策。“if”语句根据包含的条件控制何时调用代码块。

```
if(true)
{
    Debug.Log("Do the thing!");
}
```

```
if(false)
{
    // unreachable code.
    Debug.Log("Won't do a thing. ")
}
```

“if”语句参数中的条件控制语句后的代码是否被调用。这也表明，如果语句永远为 true，可能会导致不可达代码。为了将刚才看到的内容付诸实践，我们将生成一个立方体网格。然后，我们将使用“if”语句根据每个立方体与 LogicAndOperators 游戏对象的距离来设置其颜色。

```
// change the color with the if statement
if (2 < distance && distance < 4)
{
    mat.color = Color.red;
}
else
{
    mat.color = Color.white;
}
```

上述语句使用“if”语句，当到立方体的距离大于 2 且小于 4 时，将立方体颜色设置为红色。else 语句在“if”语句不为 true 时将颜色更改为白色。

![](img/c2d973d966e3bd0374c67db0671bafd0_188_0.png)

