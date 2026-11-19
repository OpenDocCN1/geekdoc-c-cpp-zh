
10. 由于第二和第三个条件由“或”操作连接，只要两个条件中有一个成功，就可以给出解。因此，我们需要检查 father_of(Y, Z)，其中 Y 和 Z 已分别实例化为 jane 和 conrad。无法为该子目标找到匹配，因此第三个条件失败。由于第二和第三个条件都失败了，目标 grandmother_of(jane, conrad) 失败。

11. 但是，整个数据库尚未被完全搜索。控制将返回到步骤 6 设置的回溯点。第一个条件有另一个匹配：mother_of(jane, Y)。

12. 变量 Y 实例化为 mike，子目标变为 mother_of(jane, mike)。

13. 现在我们需要匹配第二个条件 mother_of(Y, Z)，其中 Y 和 Z 已分别实例化为 mike 和 conrad。未找到匹配，因此它失败。

14. 现在我们需要匹配第三个条件 father_of(Y, Z)，其中 Y 和 Z 已分别实例化为 mike 和 conrad。未找到匹配，因此它失败。

经过 14 步的穷举比较，未能为目标 grandmother_of(jane, conrad) 找到匹配，因此该目标失败。

```
?- grandmother_of(jane, conrad).
```

![](img/2d62ff58ee858b9744f03ead2bbceaf2_319_0.png)

图 5.2. 演示执行模型。

## 5.3 算术运算与数据库查询

Prolog 不仅是一种数据库查询语言，也是一种通用编程语言，能够执行通用计算，拥有一套全面的运算符和内置函数。

### 5.3.1 算术运算与内置函数

本节介绍 GNU Prolog 支持的常用算术运算和函数，如表 5.1 所示。（来源：http://www.gprolog.org/manual/gprolog.html）。

| 运算符和表达式 | 含义或结果 |
| :--- | :--- |
| pi, e | 常量值 3.1415926... 和 2.718281... |
| inc(E) | E+1 |
| E1+E2, E1-E2, E1*E2, E1/E2, E1//E2 | 加法、减法、乘法、除法、整除 |
| E1 rem E2, E1 div E2 | E1 除以 E2 的余数和商 |
| E1 mod E2 | 模运算 |
| abs(E) | E 的绝对值 |
| min(E1,E2), max(E1,E2) | E1 和 E2 之间的最小值和最大值 |
| sqrt(E) | E 的平方根 |
| sin(E), cos(E), tan(E), atan(E) | E 的正弦、余弦、正切、反正切 |
| E1 ^ E2, E1 ** E2 | E1 的 E2 次幂 |
| exp(E) | e 的 E 次幂 |
| log(E), log10(E) | E 的自然对数和以 10 为底的对数 |
| X is expression | 用 X 实例化表达式的值 |
| Numeric: E1 =:= E2<br>Nonnumeric: ==(X1, X2) | 如果 E1 等于 E2，则 E1 =:= E2 成功。例如，2*2 =:= 2+2 将成功，而 ==(‘Apple’, ‘Orange’) 将失败。 |
| Numeric: E1 =\= E2<br>Nonnumeric: =\= (X1, X2) | 如果 E1 不等于 E2，则 E1 =\= E2 成功。例如，3*3 =\= 3+3 将成功，而 =\= (‘Apple’, ‘Apple’) 将失败。 |
| Numeric: E1 < E2<br>Nonnumeric: @< (X1, X2) | 如果 E1 小于 E2，则 E1 < E2 成功<br>@< (X1, X2) 如果 X1 小于 X2，则成功 |
| Numeric: E1 =< E2<br>Nonnumeric: @=< (X1, X2) | 如果 E1 小于或等于 E2，则 E1 =< E2 成功<br>@=< (X1, X2) 如果 X1 小于或等于 X2，则成功 |
| Numeric: E1 > E2<br>Nonnumeric: @> (X1, X2) | 如果 E1 大于 E2，则 E1 > E2 成功<br>@> (X1, X2) 如果 X1 大于 X2，则成功 |
| Numeric: E1 >= E2<br>Nonnumeric: @>= (X1, X2) | 如果 E1 大于或等于 E2，则 E1 >= E2 成功<br>@>= (X1, X2) 如果 X1 大于或等于 X2，则成功 |
| X is E | 赋值，例如，X is 3*(5+7)。Y is 2**10。 |

表 5.1. GNU Prolog 算术运算符和内置函数。

- 注意：
  - 在 GNU Prolog 中，算术表达式可以用中缀表示法和前缀表示法编写。例如，表达式 2*2 =:= 2+2 和 =:=(2*2, 2+2) 都会成功并返回 true。同样，表达式 ==(apple, orange) 和 apple == orange 在语法上都是有效的。作为子句，算术操作始终返回 true，因此由“和”运算符连接的下一个子句将被执行。
  - Prolog 使用 >= 表示大于或等于；但是，它使用 =< 表示小于或等于，而不是像 C、C++ 和 Java 那样使用 <=。

无需编写自己的程序，即可尝试以下内置算术函数。如果您从未使用过 Prolog 环境，可以参阅附录 B.4 中的教程，开始使用 GNU Prolog 编程环境。

```
?- Y is 5*8.                % 1. return Y = 40, yes
?- Y is 2**10.              % 2. return Y = 1024, yes
?- Y is X*2+5.              % 3. What would be the return value?
?- 2*2 =:= 2+2.             % 4. returns yes.
?- =:=(2+2, 2+2).           % 5. returns yes.
?- ==(apple, orange).       % 6. returns no.
?- apple == apple.          % 7. returns yes.
?- apple @=< orange.        % 8. returns yes.
?- Y is 5*8, 3*3 =:= 3+3.   % 9. no
?- Y is 5*8, 3*3 =:= 3*3+3. % 10. return Y = 40, yes
```

Prolog 运行时对查询打印（输出）什么？

如果目标作为子句返回 false 值，它只会打印“no”。请参见上面代码中的示例 6 和 9。变量及其值不会被打印。可以在目标中使用“write”子句来打印想要打印的名称和值。如果目标作为子句返回 true 值，它将在末尾打印“yes”。如果目标中有变量，它还会打印 变量名 = 其值。

如果发生错误，运行时还会打印错误消息。错误既不是 true 也不是 false。在上面的示例 3 中，目标“- Y is X*2+5”将返回实例化错误，因为 X 没有值，并且不能出现在赋值语句的右侧。

### 5.3.2 将数据库查询与算术运算相结合

以下示例中的代码展示了一个天气数据库，其中主要城市的季节由 weather/3 事实定义。附近的城市由 nearby/2 事实定义。hot/1 和 cold/1 规则用于将附近城市与主要城市关联。该示例还将算术运算引入数据库查询。

```
%Facts
weather(phoenix, spring, hot).
weather(phoenix, summer, hot).
weather(phoenix, fall, hot).
weather(phoenix, winter, warm).
weather(charlotte, spring, warm).
weather(charlotte, summer, hot).
weather(charlotte, fall, warm).
weather(charlotte, winter, cold).
weather(minneapolis, winter, cold).
weather(minneapolis, spring, cold).
weather(minneapolis, summer, warm).
weather(minneapolis, fall, cold).
nearby(tempe, phoenix).
nearby(mesa, phoenix).
nearby(scottsdale, phoenix).
nearby(burnsville, minneapolis).
% Rules
hot(C) :- (weather(C, spring, hot), weather(C, fall, hot));
          (D==C, nearby(C, D), hot(D)).
cold(C) :- (weather(C, spring, cold), weather(C, fall, cold));
           (D==C, nearby(C, D), cold(D)).
```

在 GNU Prolog 中输入 "trace." 目标后，将跟踪以下执行过程，列出每个统一步骤的执行方式。要取消跟踪，请输入目标 "notrace."。例如，跟踪目标 cold(X) 的执行并询问哪个城市是冷的，将生成以下输出。

```
| ?- trace.
The debugger will first creep -- showing everything (trace)
| ?- cold(X).

   1    1 Call: cold(_16) ?
   2    2 Call: weather(_16,spring,cold) ?
   2    2 Exit: weather(minneapolis,spring,cold) ?
   3    2 Call: weather(minneapolis,fall,cold) ?
   3    2 Exit: weather(minneapolis,fall,cold) ?
   1    1 Exit: cold(minneapolis) ?

X = minneapolis ? ;

   1    1 Redo: cold(minneapolis) ?
   2    2 Redo: weather(minneapolis,spring,cold) ?
   2    2 Fail: weather(_16,spring,cold) ?
   2    2 Call: _84==_16 ?
   2    2 Exit: _86==_16 ?
   3    2 Call: nearby(_16,_109) ?
   3    2 Exit: nearby(tempe,phoenix) ?
   4    2 Call: cold(phoenix) ?
   5    3 Call: weather(phoenix,spring,cold) ?
   5    3 Fail: weather(phoenix,spring,cold) ?
   5    3 Call: _157==phoenix ?
   5    3 Exit: _159==phoenix ?
   6    3 Call: nearby(phoenix,_182) ?
   6    3 Fail: nearby(phoenix,_170) ?
   4    2 Fail: cold(phoenix) ?
   3    2 Redo: nearby(tempe,phoenix) ?
   3    2 Exit: nearby(burnsville,minneapolis) ?
   4    2 Call: cold(minneapolis) ?
   5    3 Call: weather(minneapolis,spring,cold) ?
   5    3 Exit: weather(minneapolis,spring,cold) ?
   6    3 Call: weather(minneapolis,fall,cold) ?
   6    3 Exit: weather(minneapolis,fall,cold) ?
   4    2 Exit: cold(minneapolis) ?
   1    1 Exit: cold(burnsville) ?
```
