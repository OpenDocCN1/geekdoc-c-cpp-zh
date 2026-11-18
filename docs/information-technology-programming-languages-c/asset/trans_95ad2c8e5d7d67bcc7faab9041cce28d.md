
需要；同样，函数模板特化或类模板成员函数的noexcept说明符仅在需要时实例化。

## 18.5 特殊函数 [except.special]

1) 函数 std::terminate() (18.5.1) 由异常处理机制用于应对与异常处理机制本身相关的错误。函数 std::current_exception() (21.8.6) 和类 std::nested_exception (21.8.7) 可由程序用于捕获当前正在处理的异常。

### 18.5.1 std::terminate() 函数 [except.terminate]

1 在某些情况下，必须放弃异常处理而采用不那么精巧的错误处理技术。[注：这些情况是：

- (1.1) — 当异常处理机制在完成异常对象的初始化但尚未激活针对该异常的处理程序 (18.1) 时，调用一个通过异常退出的函数，或
- (1.2) — 当异常处理机制找不到针对抛出异常的处理程序 (18.3)，或
- (1.3) — 当查找处理程序 (18.3) 时遇到具有非抛出异常规范 (18.4) 的函数的最外层块，或
- (1.4) — 当栈展开 (18.2) 期间对象的销毁通过抛出异常而终止，或
- (1.5) — 当具有静态或线程存储期 (6.6.3) 的非局部变量的初始化通过异常退出，或
- (1.6) — 当具有静态或线程存储期的对象的销毁通过异常退出 (6.6.4)，或
- (1.7) — 当使用 std::atexit 或 std::at_quick_exit 注册的函数的执行通过异常退出 (21.5)，或
- (1.8) — 当没有操作数的 throw-表达式 (8.17) 尝试重新抛出异常但没有正在处理的异常 (18.1)，或
- (1.9) — 当对未捕获任何异常的对象调用函数 std::nested_exception::rethrow_nested (21.8.7)，或
- (1.10) — 当线程的初始函数执行通过异常退出 (33.3.2.2)，或
- (1.11) — 对于 ExecutionPolicy 指定此类行为 (23.19.4, 23.19.5, 23.19.6) 的并行算法，当并行算法的元素访问函数 (28.4.1) 的执行通过异常退出 (28.4.4)，或
- (1.12) — 当对引用可连接线程 (33.3.2.3, 33.3.2.4) 的 std::thread 类型对象调用析构函数或复制赋值运算符，或
- (1.13) — 当对条件变量 (33.5.3, 33.5.4) 调用 wait()、wait_until() 或 wait_for() 函数未能满足后条件。
- end note]

2 在此类情况下，将调用 std::terminate() (21.8.4)。在找不到匹配处理程序的情况下，在调用 std::terminate() 之前是否展开栈由实现定义。在查找处理程序 (18.3) 时遇到具有非抛出异常规范 (18.4) 的函数的最外层块的情况下，在调用 std::terminate() 之前栈是展开、部分展开还是根本不展开由实现定义。在所有其他情况下，在调用 std::terminate() 之前不得展开栈。实现不得根据展开过程最终会导致调用 std::terminate() 的判断而提前完成栈展开。

### 18.5.2 std::uncaught_exceptions() 函数

1 异常对象初始化完成后至异常处理程序激活完成前 (18.3)，该异常被视为未捕获。这包括栈展开。如果异常被重新抛出 (8.17, 21.8.6)，则从重新抛出点起直到重新抛出的异常被捕获止，均视为未捕获。函数 std::uncaught_exceptions() (21.8.5) 返回当前线程中未捕获异常的数量。

## 19 预处理指令 [cpp]

1 预处理指令由满足以下约束的预处理标记序列组成：序列中的第一个标记是 # 预处理标记，它（在翻译阶段 4 开始时）要么是源文件中的第一个字符（可选地后跟不包含换行符的空白），要么是后跟至少包含一个换行符的空白的标记。序列中的最后一个标记是紧随第一个标记之后的第一个换行符。即使换行符出现在否则将被视为函数式宏调用的内容中，换行符也会结束预处理指令。144)

```
preprocessing-file:
    group
group:
    group-part
    group group-part
group-part:
    control-line
    if-section
    text-line
    # conditionally-supported-directive
control-line:
    # include      pp-tokens new-line
    # define       identifier replacement-list new-line
    # define       identifier lparen identifier-listopt ) replacement-list new-line
    # define       identifier lparen ... ) replacement-list new-line
    # define       identifier lparen identifier-list , ... ) replacement-list new-line
    # undef        identifier new-line
    # line         pp-tokens new-line
    # error        pp-tokensopt new-line
    # pragma       pp-tokensopt new-line
    # new-line
```

```
if-section:
    if-group elif-groupsopt else-groupopt endif-line
if-group:
    # if      constant-expression new-line groupopt
    # ifdef   identifier new-line groupopt
    # ifndef  identifier new-line groupopt
elif-groups:
    elif-group
    elif-groups elif-group
elif-group:
    # elif    constant-expression new-line groupopt
else-group:
    # else    new-line groupopt
```

144) 因此，预处理指令通常被称为“行”。这些“行”没有其他语法意义，因为在预处理过程中的某些情况下除外，所有空白均等效（例如，参见 13.3.2 中的 # 字符串字面量创建运算符）。

```
endif-line:
  # endif   new-line

text-line:
  pp-tokens_opt   new-line

conditionally-supported-directive:
  pp-tokens new-line

lparen:
  a ( character not immediately preceded by white-space

identifier-list:
  identifier
  identifier-list , identifier

replacement-list:
  pp-tokens_opt

pp-tokens:
  preprocessing-token
  pp-tokens preprocessing-token

new-line:
  the new-line character
```

2 文本行不得以 # 预处理标记开头。条件支持指令不得以语法中出现的任何指令名称开头。条件支持指令是带有实现定义语义的条件支持指令。

3 在被跳过的组 (19.1) 中，指令语法被放宽，以允许在指令名称和随后的换行符之间出现任何预处理标记序列。

4 在预处理指令内部（从引入的 # 预处理标记之后直到终止换行符之前）预处理标记之间允许出现的唯一空白字符是空格和水平制表符（包括在翻译阶段 3 中替换注释或可能的其他空白字符的空格）。

5 实现可以有条件地处理和跳过源文件的部分、包含其他源文件以及替换宏。这些功能称为预处理，因为从概念上讲，它们发生在生成的翻译单元翻译之前。

6 除非另有说明，预处理指令内的预处理标记不受宏展开约束。

> [ 示例：在：
> #define EMPTY
> EMPTY
> # include <file.h>
> 第二行上的预处理标记序列不是预处理指令，因为它在翻译阶段 4 开始时不以 # 开头，即使在宏 EMPTY 被替换后也会如此。— 示例结束 ]

### 19.1 条件包含

```
defined-macro-operator:
  defined identifier
  defined ( identifier )

h-pp-token:
  any preprocessing-token other than >
```
