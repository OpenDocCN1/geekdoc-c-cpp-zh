

## 6.4.2 Case/Switch 语句

### 示例 6.51 布尔值的短路创建

如果短路表达式的值需要显式生成，当然可以生成，同时仍使用跳转代码以提高效率。Ada 片段

```
found_it := p /= null and then p.key = val;
```

等价于

```
if p /= null and then p.key = val then
found_it := true;
else
found_it := false;
end if;
```

并可翻译为

```
r1 := p
if r1 = 0 goto L1
r2 := r1->key
if r2 /= val goto L1
r1 := 1
goto L2
L1: r1 := 0
L2: found_it := r1
```

敏锐的读者会注意到，第一个 goto L1 可以替换为 goto L2，因为在这种情况下 r1 已经包含零。编译器的代码优化阶段也会注意到这一点，并进行更改。在代码优化器中修复此类问题，比在一开始就生成更好的代码版本要容易。代码优化器无论如何都必须能够识别跳转到冗余指令的情况，因为还有其他原因；没有必要在短路表达式求值例程中构建特殊情况。

### 示例 6.52 case 语句和嵌套 if

Algol W 及其后代的 case 语句为嵌套 if... then ... else 的特殊情况提供了替代语法。当每个条件都将同一表达式与不同的编译时常数进行比较时，以下代码（此处用 Ada 编写）

```
i := ... -- potentially complicated expression
if i = 1 then
clause.A
elseif i = 2 or i = 7 then
clause.B
elseif i in 3..5 then
clause.C
elseif i = 10 then
clause.D
else
clause.E
end if;
```

可以重写为

```
case ... -- potentially complicated expression
is
  when 1   => clause.A
  when 2 | 7 => clause.B
  when 3 .. 5 => clause.C
  when 10    => clause.D
  when others => clause.E
end case;
```

箭头后面的省略代码片段（`clause.A`、`clause.B` 等）称为 `case` 语句的分支。箭头前面的常数列表是 case 语句标签。标签列表中的常数必须互不相同，并且必须与被测试（“控制”）表达式的类型兼容。大多数语言允许此类型为任何离散值：整数、字符、枚举以及同类型的子范围。C# 和（较新版本的）Java 也允许字符串。

上面的代码的 `case` 语句版本当然比 `if ... then ... else` 语句更简洁，但语法优雅并不是在编程语言中提供 `case` 语句的主要动机。主要动机是便于生成高效的目标代码。`if ... then ... else` 语句最自然的翻译如下：

### 示例 6.53 嵌套 if 的翻译

```
r1 := ... -- calculate controlling expression
if r1 = 1 goto L1
   clause.A
   goto L6
L1: if r1 = 2 goto L2
   if r1 <> 7 goto L3
L2: clause.B
   goto L6
L3: if r1 < 3 goto L4
   if r1 > 5 goto L4
   clause.C
   goto L6
L4: if r1 <> 10 goto L5
   clause.D
   goto L6
L5: clause.E
L6:
```

`case` 语句的本意不是按顺序将其控制表达式与一系列可能的值进行测试，而是计算一个地址并以单条指令跳转到该地址。预期的目标代码的一般形式见图 6.3。标签 L6 处的省略计算可以采用多种形式。最常见的形式是简单地对数组进行索引，如图 6.4 所示。

### 示例 6.54 跳转表

```
goto L6       -- jump to code to compute address
L1: clause.A
    goto L7
L2: clause.B
    goto L7
L3: clause.C
    goto L7
   ...
L4: clause.D
    goto L7
L5: clause.E
    goto L7
L6: r1 := ...   -- computed target of branch
    goto *r1
L7:
```

图 6.3 五分支 case 语句生成的目标代码的一般形式。

```
T:  &L1       -- controlling expression = 1
    &L2
    &L3
    &L3
    &L5
    &L2
    &L5
    &L5
    &L4
    &L5
L6: if i < ...   -- controlling expression = 10
    if r1 < 1 goto L5   -- calculate controlling expression
    if r1 > 10 goto L5   -- L5 is the "else" arm
    r1 := r1 - 1   -- subtract off lower bound
    r1 := T[r1]
    goto *r1
L7:
```

图 6.4 用于控制 case 语句分支的跳转表。此代码替换图 6.3 的最后三行。

该图中标签 T 处的“代码”实际上是一个地址数组，称为跳转表。它包含 case 语句标签中找到的最低值和最高值之间（包含两端）的每个整数的一个条目。L6 处的代码检查控制表达式是否在数组范围内（如果不在，则应执行 case 语句的 others 分支）。然后它从表中获取相应的条目并跳转到该处。

### 替代实现

跳转表速度快：无论控制表达式的值如何，它都以常数时间开始执行 case 语句的正确分支。当 case 语句标签的整体集合稠密且不包含大范围时，它也节省空间。但是，如果标签集合不稠密或包含大值范围，则可能会消耗惊人的大量空间。计算要跳转到的地址的替代方法包括顺序测试、哈希和二分查找。顺序测试（如 if...then...else 语句）是首选方法，如果 case 语句标签的总数较少。它以 O(n) 时间选择一个分支，其中 n 是标签的数量。如果标签值的集合很大，但有许多缺失值且没有大范围，则哈希表很有吸引力。使用合适的哈希函数，它将在 O(1) 时间内选择正确的分支。不幸的是，哈希表（如跳转表一样）为控制测试表达式的每个可能值都需要一个单独的条目，这使得它不适用于具有大值范围的语句。二分查找可以轻松处理范围。它以 O(log n) 时间选择一个分支。

为了为所有可能的 case 语句生成良好的代码，编译器需要准备好使用各种策略。在编译期间，它可以在找到 case 语句的各个分支时为其生成代码，同时构建一个内部数据结构来描述标签集。一旦它看到所有分支，就可以决定生成哪种形式的目标代码。为了简单起见，大多数编译器只使用一些可能的实现。有些使用二分查找代替哈希。有些只生成跳转表；其他人则生成跳转表加上顺序测试。使用不太复杂的编译器的用户可能需要重构他们的 case 语句，如果生成的代码意外地大或慢。

### 语法和标签语义

与 if...then...else 语句一样，case 语句的语法细节因语言而异。不同语言使用不同的标点来分隔标签和分支。更重要的是，语言在是否允许标签范围、是否允许（或要求）默认（others）子句，以及在运行时如何处理与任何标签都不匹配的值方面有所不同。

在某些语言（例如 Modula）中，如果控制表达式的值未出现在标签列表中，则属于动态语义错误。Ada 要求标签覆盖控制表达式类型域中的所有可能值；如果该类型有非常多的值，则必须使用范围或 others 子句来完成此覆盖。在某些语言中，尤其是 C 和 Fortran 90，被测试表达式求值为缺失值并不是错误。相反，当值缺失时，整个结构没有任何效果。

## 设计与实现

## 6.6 Case 语句

Case 语句是由实现驱动的语言设计最清晰的例子之一。它们存在的主要原因是便于生成跳转表。标签列表中的范围（Pascal 或 C 中不允许）可能会略微降低效率，但二分查找仍然比等效的 if 系列快得多。

### C 的 switch 语句

C 的 case（switch）语句语法（由 C++ 和 Java 保留）在几个方面不寻常：

```
switch (... /* controlling expression */) {
    case 1: clause.A
        break;
    case 2:
    case 7: clause.B
        break;
    case 3:
    case 4: clause.C
        break;
    case 5: clause.D
        break;
    case 10: break;
    default: clause.E
        break;
}
```

这里，被测试表达式的每个可能值在 switch 中都必须有自己的标签；不允许范围。实际上，不允许标签列表，但可以通过允许标签（如上述 2、3 和 4）具有空分支来实现列表的效果，该空分支仅“贯穿”到后续标签的代码。由于允许贯穿，必须在分支末尾使用显式 break 语句退出 switch，而不是贯穿到下一个分支。在极少数情况下，能够贯穿是方便的。

### 示例 6.55 C switch 语句中的贯穿

```
letter_case = lower;
switch (c) {
    ...
    case 'A' :
        letter_case = upper;
        /* FALL THROUGH! */
    case 'a' :
        ...
        break;
    ...
}
```

