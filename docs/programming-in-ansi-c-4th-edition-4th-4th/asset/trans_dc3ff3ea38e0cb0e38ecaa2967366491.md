

给定变量（或表达式）的值与一组 case 值进行比较，当找到匹配项时，将执行与该 case 关联的语句块。switch 语句的一般形式如下所示：

```
switch (expression)
{
    case value-1:
        block-1
        break;
    case value-2:
        block-2
        break;
    ......
    default:
        default-block;
        break;
}
statement-x;
```

表达式是整数表达式或字符。Value-1、Value-2 等是常量或常量表达式（可求值为整型常量），称为 case 标签。这些值在 switch 语句中应各不相同。block-1、block-2 等是语句列表，可包含零个或多个语句。无需在这些块周围加上花括号。请注意，case 标签以冒号 (:) 结尾。

执行 switch 时，表达式的值将依次与 value-1、value-2 等值进行比较。如果找到某个 case，其值与表达式的值匹配，则执行该 case 后面的语句块。

每个块末尾的 break 语句标志着特定 case 的结束，并导致退出 switch 语句，将控制权转移到 switch 之后的 statement-x。

default 是一个可选的 case。当存在时，如果表达式的值与任何 case 值都不匹配，则将执行它。如果不存在，当所有匹配都失败时，不会采取任何操作，控制权将转到 statement-x。（ANSI C 允许使用最多 257 个 case 标签。）

switch 语句的选择过程如图 5.11 所示的流程图所示。

![](img/acff8e5ea467309778ced9af87769659_72_0.png)

**图 5.11 switch 语句的选择过程**

switch 语句可用于对学生进行评分，如上一节所述。如下所示：

```
index = marks/10;
switch (index)
{
    case 10:
    case 9:
        grade = "Honours";
        break;
    case 7:
    case 6:
        grade = "First Division";
        break;
    case 5:
        grade = "Second Division";
        break;
    case 4:
        grade = "Third Division";
        break;
    default:
        grade = "Fail";
        break;
}
printf("%s\n", grade);
```

请注意，我们使用了一个转换语句，其中 index 被定义为整数。变量 index 取以下整数值。

| 成绩 | 索引 |
|------|------|
| 100 | 10 |
| 90-99 | 9 |
| 80-89 | 8 |
| 70-79 | 7 |
| 60-69 | 6 |
| 50-59 | 5 |
| 40-49 | 4 |

该程序段说明了两个重要特性。首先，它使用了空 case。前三个 case 将执行相同的语句 grade = 'Honours'；case 7 和 case 6 的情况也相同。其次，default 条件用于所有其他情况，即成绩小于 40 时。switch 语句常用于菜单选择。例如：

```
printf(" TRAVEL GUIDE\n\n");
printf(" A Air Timings\n");
printf(" T Train Timings\n");
printf(" B Bus Service\n");
printf(" A To Agra\n");
printf("Enter your choice:");
character = getchar();
switch (character)
{
case 'A' :
    air-display();
    break;
case 'B' :
    bus-display();
    break;
case 'T' :
    train-display();
    break;
default :
    printf(" No choice\n");
}
```

可以嵌套 switch 语句。也就是说，switch 可以是 case 语句的一部分。ANSI C 允许 15 层嵌套。

### switch 语句的规则

- switch 表达式必须是整型。
- case 标签必须是常量或常量表达式。
- case 标签必须唯一。两个标签不能具有相同的值。
- case 标签必须以冒号结尾。
- break 语句将控制权转移出 switch 语句。
- break 语句是可选的。也就是说，两个或多个 case 标签可以属于相同的语句。
- default 标签是可选的。如果存在，当表达式找不到匹配的 case 标签时，将执行它。
- 最多只能有一个 default 标签。
- default 可以放在任何位置，但通常放在末尾。
- 允许嵌套 switch 语句。

## 5.8 ?: 运算符

C 语言有一个不寻常的运算符，用于进行两路判断。该运算符是 ? 和 : 的组合，并采用三个操作数。该运算符通常称为条件运算符。条件运算符的一般用法如下：

```
conditional expression ? expression1 : expression2
```

首先对条件表达式求值。如果结果非零，则对 expression1 求值并将其作为条件表达式的值返回。否则，对 expression2 求值并返回其值。例如，下面的片段

```
if (x < 0)
    flag = 0;
else
    flag = 1;
```

可以写成 flag = ( x < 0 ) ? 0 : 1;

考虑以下函数的求值：

```
y = 1.5x + 3 for x <= 2
y = 2x + 5 for x > 2
```

可以使用条件运算符按如下方式求值：

```
y = ( x > 2 ) ? ( 2 * x + 5 ) : ( 1.5 * x + 3 );
```

条件运算符可以嵌套，用于求值更复杂的赋值判断。

例如，考虑一名销售国内产品的女售货员的周薪。如果 x 是一周内销售的产品数量，她的周薪由以下公式给出：

```
salary = 4x + 100 for x < 40
300 for x = 40
4.5x + 150 for x > 40
```

这个复杂方程可以写成

```
salary = ( x != 40 ) ? ( ( x < 40 ) ? ( 4*x+100 ) : ( 4.5*x + 150 ) ) : 300 ;
```

同样的计算可以使用 if...else 语句按如下方式进行：

```
if ( x < 40 )
    salary = 4 * x + 100;
else if ( x == 40 )
    salary = 300;
else
    salary = 4.5 * x + 150;
```

使用条件运算符时，代码会更简洁，也许也更高效。但是，可读性较差。当需要多于单层嵌套的条件运算符时，最好使用 if 语句。

## 示例 5.6

员工可以每六个月初申请一次贷款，但批准的金额将根据以下公司规则确定：

- 规则 1：员工在任何时刻不能享受超过两笔贷款。
- 规则 2：允许的最大总贷款额受到限制，并取决于员工的类别。

用于处理贷款申请和批准贷款的程序如图 5.12 所示。

```
#define MAXLOAN 50000
main()
{
long int loan1, loan2, loan3, sancloan, sum23;
printf("Enter the values of previous two loans:\n");
scanf("%d %d", &loan1, &loan2);
printf("\nEnter the value of new loan:\n");
scanf("%d", &loan3);
sum23 = loan2 + loan3;
sancloan = (loan1>0) ? 0 : ((sum23>MAXLOAN)?
    MAXLOAN - loan2 : loan3 );
printf("\n\n");
printf("Previous loans pending:%d\n%d\n",loan1,loan2);
printf("Loan requested = %d\n", loan3);
printf("Loan sanctioned = %d\n", sancloan);
}
```

输出
输入前两笔贷款的值：
0 20000
输入新贷款的值：
45000
待处理的以前贷款：
0 20000
请求的贷款 = 45000
批准的贷款 = 30000
输入前两笔贷款的值：
1000 15000
输入新贷款的值：
25000
待处理的以前贷款：
1000 15000
请求的贷款 = 25000
批准的贷款 = 0

**图 5.12 条件运算符示例**

该程序使用以下变量：
loan3 - 当前贷款金额
loan2 - 待处理的以前贷款金额
loan1 - 更早之前的待处理贷款金额
sum23 - loan2 和 loan3 的总和
sancloan - 批准的贷款金额

批准新贷款的规则如下：

- 1. loan1 不应超过 MAXLOAN。
- 2. loan2 + loan3 不应超过 MAXLOAN。

请注意使用 long int 类型来声明变量。

## 编写多路选择语句的一些准则

复杂的多路选择语句需要特别注意。读者应能轻松理解其逻辑。以下是一些有助于提高可读性并便于维护的准则。

- 避免使用复合否定语句。尽可能使用肯定语句。

