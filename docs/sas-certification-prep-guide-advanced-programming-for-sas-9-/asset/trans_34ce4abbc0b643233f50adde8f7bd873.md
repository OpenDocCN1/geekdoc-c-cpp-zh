

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_425_0.png)

同样，假设宏处理器在宏调用过程中接收到以下引用：
&macvar

宏处理器将执行以下步骤：

- 1. 宏处理器检查宏变量 macvar 是否存在于本地符号表中。如果是，宏处理器从本地符号表中检索 macvar 的值。如果 macvar 不存在于本地表中，宏处理器继续执行步骤 2。
- 2. 宏处理器检查宏变量 macvar 是否存在于全局符号表中。如果是，宏处理器从全局符号表中检索 macvar 的值。如果 macvar 不存在于全局符号表中，宏处理器继续执行步骤 3。
- 3. 宏处理器将标记返回给单词扫描器。一条警告消息将写入 SAS 日志，以指示该引用未解析。

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_425_1.png)

> 注意：请记住，如果宏处理器在开放代码中接收到 %LET 语句或宏变量引用 (&macvar)，它将仅检查全局符号表中是否存在该宏变量。如果当前未执行宏程序，则本地符号表不存在。

## 多个本地符号表

如果存在嵌套宏，则在宏执行期间可以同时存在多个本地符号表。也就是说，如果你定义了一个调用另一个宏程序的宏程序，并且两个宏都创建本地符号表，那么在第二个宏执行期间将存在两个本地符号表。

## 示例

假设以下两个宏 Outer 和 Inner 已编译。名为 Outer 的宏调用名为 variX 的本地宏变量，并为其赋值为 one。然后 Outer 调用名为 Inner 的另一个宏程序。名为 Inner 的宏创建名为 variY 的本地宏变量，并将 variX 的值赋给它。

```
%macro outer;
  %local variX;
  %let variX=one;
%inner
%mend outer;

%macro inner;
  %local variY;
  %let variY=&variX;
%mend inner;
```

我们将检查当你提交以下代码时符号表会发生什么：

```
%let variX=zero;
%outer;
```

- 1. 宏处理器接收 %let variX=zero。它检查全局符号表中是否存在名为 variX 的宏变量。不存在，因此宏处理器创建 variX 并为其赋值为 zero。

| 全局符号表 |
|---|
| variX | zero |

- 2. 宏处理器接收 %outer。宏处理器从 Work.Sasmacr 中检索宏 Outer，并开始执行它。

- 3. 宏处理器遇到 %local variX。它创建一个本地符号表。宏处理器在本地表中创建宏变量 variX 并为其赋空值。这不会影响存储在全局符号表中的宏变量 variX。

| 全局符号表 |
|---|
| variX | zero |

| Outer 本地符号表 |
|---|
| variX | |

- 4. 宏处理器遇到 %let variX=one。宏处理器检查本地符号表中的 variX 并为其赋值为 one。

| 全局符号表 |
|---|
| variX | zero |

| Outer 本地符号表 |
|---|
| variX | one |

- 5. 宏处理器接收 %inner。它从 Work.Sasmacr 中检索宏 Inner，并开始执行它。

- 6. 宏处理器遇到 `%local variY;`。它创建一个本地符号表。宏处理器在此表中创建宏变量 `variY` 并为其赋空值。现在存在两个本地符号表。

| 全局符号表 | Outer 本地符号表 | Inner 本地符号表 |
|---|---|---|
| variX zero | variX one | variY |

- 7. 宏处理器遇到 `%let variY=&variX;`。它检查最近创建的本地表中的 `variX`。该符号表中不存在这样的宏变量，因此宏处理器接着检查另一个本地符号表。它从该符号表中检索值 `one` 并将该值替换到 `%LET` 语句中。然后宏处理器检查最近创建的本地符号表中是否存在名为 `variY` 的宏变量。找到该宏变量后，它将值 `one` 赋给它。

| 全局符号表 | Outer 本地符号表 | Inner 本地符号表 |
|---|---|---|
| variX zero | variX one | variY one |

- 8. `Inner` 宏执行完毕，在此宏中创建的本地符号表被删除。现在只存在一个本地符号表。

| 全局符号表 | Outer 本地符号表 |
|---|---|
| variX zero | variX one |

- 9. `Outer` 宏执行完毕，在此宏中创建的本地符号表被删除。现在不存在任何本地符号表。自 `variX` 被创建并赋值为 `zero` 以来，全局符号表未发生更改。

| 全局符号表 |
|---|
| variX zero |

如你所见，上面示例中的每个宏程序都有自己的本地符号表，该表在宏执行期间存在。当宏执行完毕时，其本地符号表及其中包含的所有本地宏变量都会被擦除。全局符号表及其中包含的所有全局宏变量将保留。

## MPRINTNEST 选项

MPRINTNEST 选项允许将宏嵌套信息写入 SAS 日志中的 MPRINT 输出。这对发送到外部文件的 MPRINT 输出没有影响。

MPRINTNEST 选项的一般形式：
OPTIONS MPRINTNEST | NOMPRINTNEST;
其中
MPRINTNEST
指定将宏嵌套信息写入 SAS 日志中的 MPRINT 输出。
NOMPRINTNEST
指定不将宏嵌套信息写入 SAS 日志中的 MPRINT 输出。

MPRINTNEST 选项的设置并不意味着 MPRINT 的设置。必须同时设置 MPRINT 和 MPRINTNEST，才能将带有嵌套信息的输出写入 SAS 日志。

## 示例

假设你已定义以下三个嵌套宏：

```
%macro outer;
  data _null_;
    inner
  run;
%mend outer;
```

```
%macro inner;
  put %innermost;
%mend inner;
```

```
%macro innermost;
  'This is the text of the PUT statement'
%mend innermost;
```

以下 SAS 日志显示在同时设置 MPRINT 和 MPRINTNEST 选项并提交对 Outer 宏的调用时写入的消息：

```
options mprint mprintnest;
%outer
```

## 表 11.10 SAS 日志

```
MPRINT(OUTER):   data _null_;
MPRINT(OUTER.INNER):   put
MPRINT(OUTER.INNER.INNERMOST): "This is the text of the PUT statement"
MPRINT(OUTER.INNER): ;
MPRINT(OUTER):   run;

This is the text of the PUT statement
NOTE: DATA statement used (Total process time):
  real time           0.00 seconds
  cpu time            0.00 seconds
```

## MLOGICNEST 选项

MLOGICNEST 选项允许在 SAS 日志的 MLOGIC 输出中显示宏嵌套信息。MLOGICNEST 的设置不影响任何当前执行宏的输出。

MLOGICNEST 选项的一般形式：

```
OPTIONS MLOGICNEST | NOMLOGICNEST;
```

其中

- MLOGICNEST 指定将宏嵌套信息写入 SAS 日志中的 MLOGIC 输出。
- NOMLOGICNEST 指定不将宏嵌套信息写入 SAS 日志中的 MLOGIC 输出。

MLOGICNEST 的设置并不意味着 MLOGIC 的设置。必须同时设置 MLOGIC 和 MLOGICNEST，才能将带有嵌套信息的输出写入 SAS 日志。

## 示例

假设你已定义以下三个嵌套宏：

```
%macro outer;
  %put THIS IS OUTER;
  %inner
%mend outer;

%macro inner;
  %put THIS IS INNER;
  %innermost
%mend inner;

%macro innermost;
  %put THIS IS INNERMOST;
%mend innermost;
```

以下 SAS 日志显示在同时设置 MLOGIC 和 MLOGICNEST 选项并提交对 Outer 宏的调用时写入的消息：

```
options mlogic mlogicnest;
%outer
```

