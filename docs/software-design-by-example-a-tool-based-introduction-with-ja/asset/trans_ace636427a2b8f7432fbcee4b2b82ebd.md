

查看类似于我们在第 19 章中将构建的虚拟机的东西，它有一个更复杂的方法定义表：

| 方法 | 基础 | 交互 | 测试 | 退出 |
| :--- | :--- | :--- | :--- | :--- |
| clear | . | X | . | . |
| constructor | X | X | X | . |
| exit | . | X | . | X |
| getCommand | . | X | . | . |
| handle | . | X | . | . |
| help | . | X | . | . |
| input | . | X | X | . |
| interact | . | X | . | . |
| list | . | X | . | . |
| message | X | . | X | . |
| next | . | X | . | . |
| print | . | X | . | . |
| run | . | X | . | . |
| setTester | . | . | X | . |
| setVM | X | . | . | . |
| stop | . | X | . | . |
| variables | . | X | . | . |

## 14.7 练习

### 函数长度

从 Walker 派生一个类，报告被检查代码中每个函数定义的行数。

### 表达式深度

从 Walker 派生一个类，报告源代码中每个顶层表达式的深度。例如，1 + 2 * 3 的深度为 2，而 max(1 + 2 + 3) 的深度为 3（函数调用一层，第一次加法一层，嵌套加法一层）。

### 向下和向上

修改 Walker，使用户可以指定在向下遍历树时在节点上执行一个操作，以及在向上遍历时执行另一个操作。（提示：要求用户在其类中指定 Nodename_downward 和/或 Nodename_upward 方法，然后在遍历树时使用字符串连接来构造方法名。）

### 跨文件汇总

创建一个名为 sniff.js 的命令行程序，用于检查任意数量源文件中的样式违规。传递给 sniff.js 的第一个命令行参数必须是一个 JavaScript 源文件，该文件导出一个名为 Check 的从 Walker 派生的类，以实现用户想要的检查。其他命令行参数必须是要检查的 JavaScript 源文件的名称：

```
node sniff.js my-check.js source-1.js source-2.js
```

### 查找断言

编写一个名为 find-assertions.js 的程序，查找所有对 assert 或 assert.something 的调用，并打印断言消息（如果有）。

### 查找缺失参数

- 1. 为什么在检查名称长度的示例中，参数 x 没有显示为规则违规？
- 2. 修改示例，使其显示。

### 查找嵌套索引

编写一个工具，查找使用嵌套索引的地方，即程序中包含类似 arr[table[i]] 的表达式的地方。

### 动态查找

- 1. 编写一个函数 dynamicExecution，它接受一个对象、方法名称以及零个或多个参数作为参数，并在该对象上调用该方法：

```
dynamicExecution(obj, 'meth', 1, 'a')
// same as obj.meth(1, 'a')
```

- 2. 这对什么不起作用？

### 生成器和数组

- 1. 编写一个生成器，它接受一个由数组组成的二维表，并按列主序返回值。
- 2. 编写另一个生成器，它接受类似的表，并按行主序返回值。

### 生成器和标识符

使用生成器重写检查标识符长度的工具。

![](img/ef0b32257c91306664f4afb70f15ec6f_216_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

已定义术语：字节码、代码覆盖率（测试中）、编译器、装饰器模式、宏、嵌套函数、计算机科学中的两个难题

我们从第 4 章就开始编写测试，但它们实际上检查了我们多少代码？找出这一点的一种方法是使用像 Istanbul¹ 这样的代码覆盖率工具，它在程序执行时监视程序，并跟踪哪些行已运行、哪些未运行。确保每行至少被测试一次并不能保证代码无错误，但任何未运行的代码都不应被信任。

我们的代码覆盖率工具将跟踪哪些函数已被调用、哪些未被调用。与其重写 Node² 来为我们跟踪这些，不如通过用 Acorn³ 解析代码、将所需指令插入 AST，然后将 AST 转回代码来修改函数本身。

> **简单通常并非如此**
> 
> 乍一看，使用正则表达式查找每个看起来像函数定义开头的行，并在每个后面插入一行来记录我们想要的信息，似乎简单得多。当然，如果有人有很多参数，可能会将函数头拆分为多行，而且注释或字符串中可能嵌入看起来像函数定义的内容。没过多久，我们的简单解决方案就会变成一个糟糕实现的、只解析 JavaScript 子集且无人理解的解析器。使用全功能解析器并处理 AST 几乎总是更少工作。

## 15.1 如何用另一个函数替换一个函数？

我们需要的第一件事是一种包装任意函数调用的方法。如果我们在 JavaScript 中声明一个带有 ...args 这样的参数的函数，调用中所有与常规参数不对齐的“额外”参数都会被塞入变量 args 中（图 15.1）。我们也可以通过将值放入变量并使用 func(...var) 来展开这些值来调用函数。args 和 vars 这两个名称没有什么特别之处：重要的是省略号 ...

我们可以使用 ...args 来捕获函数调用的所有参数，并将其转发给另一个函数。让我们先创建参数数量可变、运行完成或抛出异常的函数，然后运行它们以确保它们按我们想要的方式工作：

![](img/ef0b32257c91306664f4afb70f15ec6f_218_0.png)

### 图 15.1: 使用 ...args 捕获和展开参数。

```
let zero = () => console.log('zero')
let one = (first) => console.log(`one(${first})`)
let two = (first, second) => console.log(`two(${first}, ${second})`)

let error = () => {
  console.log('error')
  throw new Error('from error')
  console.log('should not reach this')
}

const runAll = (title) => {
  console.log(title)
  zero()
  one(1)
  two(1, 2)
  try {
    error()
  } catch (error) {
    console.log(`caught ${error} as expected`)
  }
}

runAll('first time')
```

我们现在可以编写一个函数，它将一个函数作为输入，并创建一个新函数来处理原始函数中的所有错误：

```
const replace = (func) => {
  return (...args) => {
    console.log('before')
    try {
      const result = func(...args)
      console.log('after')
      return result
    } catch (error) {
      console.log('error')
      throw error
    }
  }
}

zero = replace(zero)
one = replace(one)
two = replace(two)
error = replace(error)

runAll('second time')
```

让我们试一下：

```
first time
zero
one(1)
two(1, 2)
error
caught Error: from error as expected

second time
before
zero
after
before
one(1)
after
before
two(1, 2)
after
before
error
caught Error: from error as expected
```

这是 **装饰器** 设计模式的一个示例。装饰器是一种函数，其工作是以某种通用方式修改其他函数的行为。某些语言（如 Python*）内置了装饰器，我们可以像在这里所做的那样将其添加到大多数其他语言中。

## 15.2 如何生成 JavaScript？

我们可以使用装饰器将程序中的每个函数替换为一个跟踪是否被调用的函数，但手动将装饰器应用到每个函数会很乏味。我们真正想要的是一种自动为所有函数做到这一点的方法，为此我们需要解析和生成代码。

**其他方法**

实现我们想要的第三种方法是让系统将代码转换为可运行的指令，然后修改这些指令。这种方法通常用于 Java^5 等编译语言，其中编译器生成的字节码被保存在文件中以供运行。我们在这里无法这样做，因为 Node 在单个步骤中编译和运行代码。

我们的工具将使用 Acorn 解析 JavaScript 以创建 AST，修改 AST，然后使用名为 Escodegen^6 的库将 AST 转回 JavaScript。首先，让我们看看一个简单函数定义的 AST，它是 73 行格式化良好的 JSON。

```
import acorn from 'acorn'
```

