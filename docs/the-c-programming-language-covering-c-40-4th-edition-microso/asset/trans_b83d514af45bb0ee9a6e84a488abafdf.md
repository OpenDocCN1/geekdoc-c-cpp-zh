

would be declared, but it could never be used. Note, however, that by placing i's declaration in a block, the example is valid.

## 8.1 终点和可达性

Every statement has an _end point_. In intuitive terms, the end point of a statement is the location that immediately follows the statement. The execution rules for composite statements (statements that contain embedded statements) specify the action that is taken when control reaches the end point of an embedded statement. For example, when control reaches the end point of a statement in a block, control is transferred to the next statement in the block.

If a statement can possibly be reached by execution, the statement is said to be _reachable_. Conversely, if there is no possibility that a statement will be executed, the statement is said to be _unreachable_.

In the example

```
void F() {
    Console.WriteLine("reachable");
    goto Label;
    Console.WriteLine("unreachable");
    Label:
    Console.WriteLine("reachable");
}
```

the second invocation of `Console.WriteLine` is unreachable because there is no possibility that the statement will be executed.

A warning is reported if the compiler determines that a statement is unreachable. It is specifically not an error for a statement to be unreachable.

To determine whether a particular statement or end point is reachable, the compiler performs flow analysis according to the reachability rules defined for each statement. The flow analysis takes into account the values of constant expressions (§7.19) that control the behavior of statements, but the possible values of nonconstant expressions are not considered. In other words, for purposes of control flow analysis, a nonconstant expression of a given type is considered to have any possible value of that type.

In the example

```
void F() {
    const int i = 1;
    if (i == 2) Console.WriteLine("unreachable");
}
```

the boolean expression of the if statement is a constant expression because both operands of the == operator are constants. As the constant expression is evaluated at compile time, producing the value false, the Console.WriteLine invocation is considered unreachable. However, if i is changed to be a local variable

```
void f() {
    int i = 1;
    if (i == 2) Console.WriteLine("reachable");
}
```

the Console.WriteLine invocation is considered reachable, even though, in reality, it will never be executed.

> **埃里克·利佩特** 人类知道始终为 false 的许多其他表达式，流分析器并不认为它们为 false。例如，如果将上述 if 语句的条件替换为 `(i * 0 == 0)`，那么根据规范，后果将是可达的——尽管你和我知道它在实际中不会可达。

The block of a function member is always considered reachable. By successively evaluating the reachability rules of each statement in a block, the reachability of any given statement can be determined.

In the example:

```
void f(int x) {
    Console.WriteLine("start");
    if (x < 0) Console.WriteLine("negative");
}
```

the reachability of the second Console.WriteLine is determined as follows:

- The first Console.WriteLine expression statement is reachable because the block of the F method is reachable.
- The end point of the first Console.WriteLine expression statement is reachable because that statement is reachable.
- The if statement is reachable because the end point of the first Console.WriteLine expression statement is reachable.
- The second Console.WriteLine expression statement is reachable because the boolean expression of the if statement does not have the constant value false.

There are two situations in which it is a compile-time error for the end point of a statement to be reachable:

- Because the switch statement does not permit a switch section to “fall through” to the next switch section, it is a compile-time error for the end point of the statement list of a switch section to be reachable. If this error occurs, it is typically an indication that a break statement is missing.
- It is a compile-time error for the end point of the block of a function member that computes a value to be reachable. If this error occurs, it typically is an indication that a return statement is missing.

> **比尔·瓦格纳** 可达代码的规则设计为倾向于假设代码是可达的。例如，以下示例不会为不可达代码生成任何警告：
>
> ```csharp
> public class Program
> {
>     public static int counter = 5;
>
>     static void Main(string[] args)
>     {
>         if (counter == 6)
>             Console.WriteLine("weird");
>         else
>             Console.WriteLine("normal");
>     }
> }
> ```
>
> 对人类读者来说，很明显“weird”永远不会出现在控制台上。语言规则不遵循相同的推理。

## 8.2 块

A block permits multiple statements to be written in contexts where a single statement is allowed.

```
block:
{ statement-list_opt }
```

A block consists of an optional statement-list (§8.2.1), enclosed in braces. If the statement list is omitted, the block is said to be empty.

A block may contain declaration statements (§8.5). The scope of a local variable or constant declared in a block is the block.

Within a block, the meaning of a name used in an expression context must always be the same (§7.6.2.1).

A block is executed as follows:

- If the block is empty, control is transferred to the end point of the block.
- If the block is not empty, control is transferred to the statement list. When and if control reaches the end point of the statement list, control is transferred to the end point of the block.

The statement list of a block is reachable if the block itself is reachable.

The end point of a block is reachable if the block is empty or if the end point of the statement list is reachable.

A block that contains one or more yield statements (§8.14) is called an *iterator block*. Iterator blocks are used to implement function members as *iterators* (§10.14). Some additional restrictions apply to *iterator* blocks:

- It is a compile-time error for a return statement to appear in an *iterator block* (but yield return statements are permitted).
- It is a compile-time error for an *iterator block* to contain an unsafe context (§18.1). An iterator block always defines a safe context, even when its declaration is nested in an unsafe context.

### 8.2.1 语句列表

A *statement list* consists of one or more statements written in sequence. Statement lists occur in blocks (§8.2) and in switch-blocks (§8.7.2).

```
statement-list:
   statement
   statement-list  statement
```

A statement list is executed by transferring control to the first statement. When and if control reaches the end point of a statement, control is transferred to the next statement. When and if control reaches the end point of the last statement, control is transferred to the end point of the statement list.

A statement in a statement list is reachable if at least one of the following is true:

- The statement is the first statement and the statement list itself is reachable.
- The end point of the preceding statement is reachable.
- The statement is a labeled statement and the label is referenced by a reachable goto statement.

> **弗拉基米尔·列舍特尼科夫** 当 goto 语句位于包含 finally 块的 try 语句的 try 或 catch 块内，且带标签的语句位于 try 语句之外，并且 finally 块的终点不可达时，不应用此规则。例如：
>
> ```
> class C
> {
>     static void Main()
>     {
>         int x;
>         try
>         {
>             goto A; // Reachable statement
>         }
>         finally
>         {
>             throw new System.Exception();
>         }
>     }
> A: x.ToString(); // Unreachable statement
> }
> ```

The end point of a statement list is reachable if the end point of the last statement in the list is reachable.

## 8.3 空语句

An empty-statement does nothing.

```
empty-statement:
    ;
```

An empty statement is used when there are no operations to perform in a context where a statement is required.

