

示例中没有 EXIT 语句，因为不需要。EXIT 语句被隐式地放置在循环顶部。条件逻辑检查范围索引是否小于范围顶部，当该条件不满足时退出。

如果你将第 2 行中范围的底部和顶部颠倒过来，如下所示：

```
2 FOR i IN REVERSE 3..1 LOOP
```

你将在处理任何语句之前退出，因为入口守卫会发现 3 不小于 1。请试一试，看看范围 FOR 循环背后的嵌入式逻辑。

## WHILE 循环语句

WHILE 循环与简单循环一样，是显式块结构。WHILE 循环以入口守卫条件开始。WHILE 循环要求你管理循环的退出条件（典型情况）或条件，但仅在需要循环索引值时才要求你管理循环索引值。WHILE 循环是入口守卫循环，可能不包含循环索引。例如，当你对集合中的数据事件或行返回进行守卫时，可以排除计数器索引。WHILE 循环基于真值工作，真值可以通过多种方式确定，如示例所示。

WHILE 循环的原型为

```
WHILE { TRUE | NOT FALSE | { condition | condition | ... } } LOOP
    repeating_statements
    [ counter_management_statements ]
END LOOP;
```

入口守卫循环可以在守卫条件未能返回布尔真值时阻止入口，当你将其编码为询问肯定性问题（while true）时也是如此。同样，如果你使用 NOT 运算符询问否定性问题（while not false），当返回的值不是假时，守卫条件可以阻止入口。如果这听起来很熟悉，那应该如此，因为这是我们在条件语句和三值逻辑中处理过的相同问题。失败可能发生，因为比较操作、表达式或布尔值返回了 null 值。这就是为什么你需要在进入 WHILE 循环之前提供保障措施。如果没有保障措施，你的程序可能永远不会进入入口守卫循环，因为 null 值既不是真也不是假。保障措施在变量包含运行时 null 值时，为其分配默认的真或假值。

以下示例实现了带有比较条件的 WHILE 循环。WHILE 循环使用循环索引值和数字字面量作为哨兵值。在升序索引模型中，当循环索引小于哨兵值时，循环继续管理可重复的语句逻辑。同样，在降序索引模型中，当索引大于哨兵值时，WHILE 循环管理可重复的语句逻辑。

以下演示了传统的升序索引模型：

```
SQL> DECLARE
2  lv_counter NUMBER := 1;
3  BEGIN
4  WHILE (lv_counter < 3) LOOP
5      dbms_output.put_line('Index ['||lv_counter||'].');
6      lv_counter := lv_counter + 1;
7  END LOOP;
8  END;
9  /
```

第 2 行声明计数器索引值，从而无需在 WHILE 循环之前编写保障逻辑。第 4 行将循环索引与哨兵值进行比较，第 6 行递增索引计数器。在相同值范围内的降序索引模型会将第 2 行的 lv_counter 变量赋值为 3，并且你会在第 4 行编写退出条件，如下所示：

```
4 WHILE (lv_counter > 1) LOOP
```

它打印以下内容：

```
Index [1].
Index [2].
```

WHILE 循环的行为类似于入口守卫的简单循环。区别在于，当你以等于第一个索引值的值启动计数器时，无法在循环顶部实现通用索引计数器。这意味着在 WHILE 循环中使用 CONTINUE 或 CONTINUE WHEN 语句会变得更棘手，除非你将计数器逻辑作为循环中的第一条指令。

基于索引的 WHILE 循环的丑陋版本如下：

```
SQL> DECLARE
  2  /* Initialize at beginning of the range. */
  3  lv_counter NUMBER := 1;
  4  BEGIN
  5    WHILE (lv_counter < 6) LOOP
  6    /* True for all even numbers – print odd results. */
  7    IF MOD(lv_counter,2) = 0 THEN
  8    /* Must increment here to avoid an infinite loop when
  9    the logic for a CONTINUE statement is met. */
 10    lv_counter := lv_counter + 1;
 11    CONTINUE;
 12    ELSE /* Contains all repeatable statements. */
 13    dbms_output.put_line('Index ['||lv_counter||'].');
 14    /* Increment here for all iterations where the logic
 15    for a CONTINUE statement is unmet. */
 16    lv_counter := lv_counter + 1;
 17    END IF;
 18    END LOOP;
 19    END;
 20  /
```

计数器逻辑出现在第 10 行和第 16 行。它应该只出现一次，并且位于 WHILE 循环顶部。第 7 行的 IF 语句分支程序逻辑。它跳过偶数并打印奇数。第 10 行的计数器逻辑仅针对偶数发生，并且必须紧跟在 CONTINUE 指令之前（否则将变成无限循环）。

ELSE 块在索引值为奇数时也会递增计数器。在单个循环中存在两个递增计数器指令，使得上述程序成为一个糟糕的解决方案。这也是一个丑陋的解决方案，因为计数器逻辑出现了两次，而应该只出现一次。计数器还应该是循环中的第一条指令。它不是第一条指令，因为索引值从密集填充索引的第一个值开始。密集填充索引通常由连续整数组成。

你可以通过两个更改将丑陋的代码替换为糟糕的（真正次优的）代码。将循环索引计数器从 0 开始，即起始索引值减一，并将计数器管理逻辑仅放置在循环顶部一次。

以下程序实现了这两个更改：

```
SQL> DECLARE
  2  /* Initialize one below the range. */
  3  lv_counter NUMBER := 0;
  4  BEGIN
  5

  6  WHILE (lv_counter < 6) LOOP
  7  /* Must increment here to avoid an infinite loop when
  8  the logic for a CONTINUE statement is met. */
  9  lv_counter := lv_counter + 1;
 10

 10 /* True for all even numbers - print only odd results. */
 11 IF MOD(lv_counter,2) = 0 THEN
 12 CONTINUE;
 13 ELSE /* Contains all printable statements. */
 14 dbms_output.put_line('Index ['||lv_counter||'].');
 15 END IF;
 16 END LOOP;
 17 END;
 18

 19 /
```

第 3 行将 lv_counter 值设置为 0，即第一个索引值减一。此更改使得可以将计数器管理逻辑放置在循环顶部。你在数组和表集合中经常使用这种解决方案，它们的索引始终从 1 开始。

第 8 行在一个位置保存循环的计数器逻辑。第 12 行的 CONTINUE 语句告诉循环跳到顶部并评估下一个 IF 值，在那里它会立即递增计数器。问题是我们有一个不必要的 IF 语句。我们可以通过采用 CONTINUE WHEN 语句来替换它，如以下优秀程序所示：

```
SQL> DECLARE
  2  /* Initialize one below the range. */
  3  lv_counter NUMBER := 0;
  4  BEGIN
  5

  6  WHILE (lv_counter < 6) LOOP
  7  /* Must increment here to avoid an infinite loop when
  8  the logic for a CONTINUE statement is met. */
  9  lv_counter := lv_counter + 1;
 10

 10 /* Continue when an even number. */
 11 CONTINUE WHEN MOD(lv_counter,2) = 0;
 12

 13 /* Contains all printable statements. */
 14 dbms_output.put_line('Index ['||lv_counter||'].');
 15 END LOOP;
 16 END;
 17

 18 /
```

索引值在第 3 行初始化为范围起始值减一。计数器逻辑在循环顶部出现一次，即第 8 行。CONTINUE WHEN 语句管理循环迭代的跳过，且第 14 行仅在索引值为奇数时才能到达。WHILE 循环示例程序的优秀、糟糕和丑陋版本都仅在以下范围内打印奇数：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_218_0.png)

尽管在 WHILE 循环中使用 CONTINUE 语句的逻辑有效，但还有另一种方法，即使用 GOTO 语句和标签。它们共同也让我们避免在两个位置实现和维护索引计数器逻辑。但是，GOTO 语句要求我们将计数器放在循环底部才能工作。

下一个程序通过使用前一个程序的递减版本来演示 GOTO 和标签结构：

```
SQL> DECLARE
  2    lv_counter NUMBER := 6;
  3

  4  BEGIN
  5    WHILE (lv_counter > 0) LOOP
  6      /* True for all even numbers. */
  7      IF MOD(lv_counter,2) = 0 THEN
  8        /* Must branch to the index counter logic to avoid
  9        an infinite loop. */
 10      GOTO decrement_index;
 11      ELSE /* Collects all repeatable statements. */
 12        dbms_output.put_line('Index ['||lv_counter||'].' );
 13      END IF;
 14

 15     << decrement_index >>
 16     /* Decrement here for all iterations. */
 17     lv_counter := lv_counter - 1;
 18    END LOOP;
 19  END;
 20 /
```

第 6 行仍然检查偶数，但当 IF 语句为真时，它将处理重定向到 decrement_index 标签。第 14 行的 decrement_index 标签是你找到递减逻辑的地方。

如你所见，当你希望守卫循环入口时，WHILE 循环很有用。缺点是，如果你不理解逻辑或方法，WHILE 循环可能会限制你使用 CONTINUE 或 CONTINUE WHEN 语句跳过逻辑的方式。

CONTINUE 和 CONTINUE WHEN 语句应消除任何使用 GOTO 语句的需要。应避免使用 GOTO 语句和标签。

