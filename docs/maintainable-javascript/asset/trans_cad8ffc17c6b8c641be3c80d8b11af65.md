

尽管语法相似，JavaScript 的 switch 语句与其他语言的行为不同：switch 语句中可以使用任何类型的值，任何表达式都可以作为有效的 case。其他语言分别要求使用原始值和常量。

## 缩进

JavaScript 开发者之间对 switch 语句的缩进存在争议。许多人使用 Java 风格格式化 switch 语句，如下所示：

```
switch(condition) {
    case "first":
        // code
        break;
    case "second":
        // code
        break;
    case "third":
        // code
        break;
    default:
        // code
}
```

此格式的独特之处在于：

- 每个 case 语句相对于 switch 关键字缩进一级。
- 从第二个 case 语句开始，每个 case 语句前后各有一个空行。

使用这种风格时，switch 语句的格式很少包含在样式指南中，主要原因是许多编辑器会自动使用这种格式。

虽然这是我偏好的格式，但 Crockford 的代码规范和 Dojo 样式指南都推荐略有不同的格式：

```
switch(condition) {
    case "first":
        // code
        break;
    case "second":
        // code
        break;
    case "third":
        // code
        break;
    default:
        // code
}
```

此格式与前一种格式的主要区别在于 `case` 关键字与 `switch` 关键字对齐在同一列。还要注意，语句的各部分之间没有空行。JSLint 默认期望 `switch` 语句使用这种缩进格式，如果 `case` 未与 `switch` 对齐，则会发出警告。该选项也可以通过“容忍混乱的空白”选项打开和关闭。如果包含额外的空行，JSLint 不会发出警告。

与编码风格的其他方面一样，此选择完全取决于个人偏好。

## 贯穿（Fall-through）

另一个常见的争论来源是，从一个 `case` 贯穿到另一个 `case` 是否是可接受的做法。在 `case` 结尾意外省略 `break` 是非常常见的错误来源，因此 Douglas Crockford 主张每个 `case` 应该以 `break`、`return` 或 `throw` 结尾，毫无例外。当一个 `case` 贯穿到另一个 `case` 时，JSLint 会发出警告。

我同意那些认为贯穿是一种可接受的编程方法的人，只要它被明确指示，例如：

```
switch(condition) {
    // obvious fall through
    case "first":
    case "second":
        // code
        break;

    case "third":
        // code

    /* falls through*/
    default:
        // code
}
```

这个 `switch` 语句有两个明显的贯穿。第一个 `case` 贯穿到第二个，这被认为是一种可接受的做法（即使是 JSLint 也是如此），因为仅针对第一个 `case` 没有要运行的语句，并且两个 `case` 语句之间没有额外的行分隔。

第二个例子是 `case "third"`，它贯穿到 `default` 处理程序。这个贯穿用注释标记，以指示开发者的意图。在此代码中，很明显该 `case` 是有意贯穿而不是错误。JSHint 通常在 `case` 贯穿时发出警告，除非你包含此注释，在这种情况下警告被关闭，因为你已表明这不是错误。

Crockford 的代码规范完全禁止 switch 语句中的贯穿。jQuery 核心样式指南提到其代码中使用了贯穿，Dojo 样式指南给出了一个贯穿注释的示例。我的建议是允许贯穿，只要使用注释来表明贯穿是有意的。

## default

关于 switch 的另一个争议点是是否需要 default case。有些人认为即使默认操作是不执行任何操作，也应始终包含 default，如下所示：

```
switch(condition) {
    case "first":
        // code
        break;
    case "second":
        // code
        break;
    default:
        // do nothing
}
```

你可能会发现遵循此模式的开源 JavaScript 代码，包含 default 并只留下注释说明那里不应该发生任何事情。尽管没有样式指南对此有明确规定，Douglas Crockford 的《JavaScript 编程语言代码规范》和 Dojo 样式指南都将 default 作为其标准 switch 语句格式的一部分。

我的偏好是当没有默认操作时省略 default，并使用注释进行标注，如本示例所示：

```
switch(condition) {
    case "first":
        // code
        break;
    case "second":
        // code
        break;
    } // no default
```

这样，代码作者的意图就很明确，即不应该有默认操作，并且通过不包含额外不必要的语法来节省一些字节。

## with 语句

with 语句改变了包含上下文对变量的解释方式。它允许访问特定对象的属性和方法，就好像它们是局部变量和函数一样，完全省略对象标识符。with 的意图是减少开发者在近距离使用多个对象成员时需要输入的内容。例如：

```javascript
var book = {
    title: "Maintainable JavaScript",
    author: "Nicholas C. Zakas"
};
var message = "The book is ";
with (book) {
    message += title + " by " + author;
}
```

在此代码中，with 语句用于增强花括号内的标识符解析，允许将 book 的属性访问为变量。问题是很难说清 title 和 author 来自哪里。不清楚这些是 book 的属性，而 message 是局部变量。这种困惑实际上远远超出了开发者范围，JavaScript 引擎和压缩器被迫跳过此部分的优化，以免猜错。

with 语句在严格模式下实际上是被禁止的，会导致语法错误，表明 ECMAScript 委员会认为不应再使用 with。Crockford 的代码规范和 Google JavaScript 样式指南都禁止使用 with。我强烈建议避免使用 with 语句，因为它阻止你轻松地将严格模式应用到代码中（这是我推荐的做法）。

## for 循环

有两种 for 循环：JavaScript 从 C 和 Java 继承的传统 for 循环，以及遍历对象属性的 for-in 循环。这两个循环虽然相似，但有两种非常不同的用途。传统 for 循环通常用于遍历数组的成员，例如：

```javascript
var values = [1, 2, 3, 4, 5, 6, 7],
    i, len;
for (i=0, len=values.length; i < len; i++) {
    process(values[i]);
}
```

修改循环进行方式有两种（除了使用 return 或 throw 语句）。第一种是使用 break 语句。使用 break 会导致循环立即退出，即使循环尚未完成所有迭代也不会继续运行。例如：

```javascript
var values = [ 1, 2, 3, 4, 5, 6, 7 ],
    i, len;

for (i=0, len=values.length; i < len; i++) {
    if (i == 2) {
        break; // no more iterations
        process(values[i]);
    }
}
```

此循环体将执行两次，然后在第三次执行 process() 之前退出，即使 values 数组包含三个以上的项目。

修改循环进行方式的第二种方法是使用 continue。continue 语句会立即退出循环；但是，循环将继续下一次迭代。示例如下：

```javascript
var values = [ 1, 2, 3, 4, 5, 6, 7 ],
    i, len;

for (i=0, len=values.length; i < len; i++) {
    if (i == 2) {
        continue; // skip just this iteration
    }
    process(values[i]);
}
```

此循环体执行两次，跳过第三次，并从第四次迭代开始。然后循环将继续直到最后一次迭代，除非受到其他干扰。

Crockford 的代码规范禁止使用 continue。他的观点是，使用 continue 的代码可以更好地使用条件来编写。例如，前面的示例可以重写为：

```javascript
var values = [ 1, 2, 3, 4, 5, 6, 7 ],
    i, len;

for (i=0, len=values.length; i < len; i++) {
    if (i != 2) {
        process(values[i]);
    }
}
```

Crockford 认为这种模式更易于开发者理解且不易出错。Dojo 样式指南明确指出，continue 和 break 都可以使用。我的建议是尽可能避免使用 continue，但没有理由完全禁止它。代码的可读性应决定其用法。

使用 continue 时，JSLint 会发出警告。使用 continue 时，JSHint 不会发出警告。

