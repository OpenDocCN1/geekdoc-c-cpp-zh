

![](img/ef0b32257c91306664f4afb70f15ec6f_240_0.png)

图 16.4: 生成文档时填写标题。

```
<li><code>args</code> <code>string []</code>: arguments to parse.</li>
<li><code>defaults</code> <code>Object</code>: default values.</li>
</ul>
<blockquote>
<p>Program configuration object.</p>
<blockquote>
<p>BaseProcessor</p>
<h2>Base processing class.</h2>
<p>constructor</p>
<h3 id="constructor">constructor</h3>
<p>Build base processor.</p>
<h3 id="run">run</h3>
<p>Pass input to output.</p>
<ul>
<li><code>input</code> <code>stream</code>: where to read.</li>
<li><code>output</code> <code>stream</code>: where to write.</li>
</ul>
</blockquote>
</body></html>
```

## 16.4 代码即数据

我们有一段时间没有明确提出这个观点了，所以在这里重申：代码只是另一种数据，我们可以像处理其他任何数据一样处理它。将代码解析为 AST 与将 HTML 解析为 DOM 没有区别；在这两种情况下，我们只是将人们易于编写的文本表示转换为程序易于操作的数据结构。从该数据中提取内容以创建报告，与从医院数据库中提取数字以报告月度疫苗接种率没有区别。

将代码视为数据使我们能够用单个命令完成常规编程任务，从而为我们留出更多时间思考那些（尚无法）自动化的任务。这是工具驱动软件工程方法的基础；正如数学家阿尔弗雷德·诺斯·怀特海曾经写道：“文明的进步在于扩大我们可以无需思考即可执行的重要操作的数量。”

## 16.5 练习

### 构建索引

修改文档生成器，以生成所有找到的类和方法的字母索引。索引条目应为指向相应项目文档的超链接。

### 记录异常

扩展文档生成器，以允许人们记录函数抛出的异常。

### 弃用警告

为文档生成器添加一个功能，允许作者将函数和方法标记为 *弃用*（即，表示虽然它们仍然存在，但不应使用，因为它们正在被逐步淘汰）。

### 用法示例

增强文档生成器，使得如果文档注释中出现水平分隔线 ---，则其后的文本将被排版为用法示例。（文档注释可能包含多个用法示例。）

### 单元测试

使用 Mocha 为文档生成器编写单元测试。

### 函数摘要

修改文档生成器，使得函数内部使用 /* 的行注释在该函数的文档中格式化为项目符号列表。

### 交叉引用

修改文档生成器，使得一个类或函数的文档可以包含指向其他类或函数的 Markdown 链接。

### 数据类型

修改文档生成器，以允许作者以与 JSDoc⁷ 相同的方式定义新数据类型。

### 内联参数文档

某些文档生成器将参数的文档放在与参数同一行上：

```
/**
 * Transform data.
 */
function process(
    input,  /* {stream} where to read */
    output, /* {stream} where to write */
    op      /* {Operation} what to do */
) {
} // body would go here
```

修改文档生成器以处理此情况。

### 测试即文档

Python 的 doctest⁸ 库允许程序员将单元测试作为文档嵌入到他们的程序中。编写一个工具，该工具：

- 1. 查找以块注释开头的函数。
- 2. 从这些块注释中提取代码和输出，并将其转换为断言。

例如，给定以下输入：

```
const findIncreasing = (values) => {
/**
 * > findIncreasing([1])
 * [ 1 ]
 * > findIncreasing([1])
 * [1]
 * > findIncreasing([1, 2])
 * [1, 2]
 * > findIncreasing([2, 1])
 * [2]
 */
}
```

该工具将生成：

```
assert.deepStrictEqual(findIncreasing([1]), [1])
assert.deepStrictEqual(findIncreasing([1]), [1])
assert.deepStrictEqual(findIncreasing([1, 2]), [1, 2])
assert.deepStrictEqual(findIncreasing([2, 1]), [2])
```

## 模块打包器

定义的术语：入口点，模块打包器，传递闭包

JavaScript 是 25 年前匆匆设计的，用于使网页具有交互性。没有人意识到它会变得如此流行，因此它不包括大型程序所需的功能支持。其中一项功能是将一组源文件转换为单个文件的方法，以便浏览器可以通过一个请求加载所需内容。

模块打包器查找应用程序依赖的所有文件，并将它们合并为一个可加载的文件（图 17.1）。加载此文件效率更高：字节数相同，但只需一个网络请求。（有关此为何重要的提醒，请参见表 2.1。）打包文件还会测试依赖项是否实际解析，以便应用程序至少有机会运行。

打包需要一个入口点，即开始搜索依赖项的位置。在此基础上，它会查找所有依赖项，将它们合并为一个文件，并确保加载后它们能够正确地相互查找。下面的各节将逐一介绍这些步骤。

### 17.1 我们将使用什么作为测试用例？

我们的第一个测试用例是一个不需要任何内容的单文件：

```
const main = () => {
 console.log('in main')
}
module.exports = main
```

in main

对于第二个测试，main.js 要求 other.js：

```
const other = require('./other')
const main = () => {
 console.log(other('main'))
}
module.exports = main
```

而 other.js 不需要任何内容：

```
const other = require('./other')
const main = () => {
 console.log(other('main'))
}
module.exports = main
```

![](img/ef0b32257c91306664f4afb70f15ec6f_244_0.png)

图 17.1: 将多个模块合并为一个。

我们期望的输出是：

```
other called from main
```

> **为什么使用 require？**
>
> 我们的测试用例使用旧式的 `require` 函数，并将需要在模块外可见的内容分配给 `module.exports`，而不是使用 `import` 和 `export`。我们曾尝试使用后者编写本章，但一直在绊倒，不知道我们是在谈论 Node 模块加载器中的 `import` 还是我们正在构建的 `import`。在构建编程工具时，这种混淆很常见；我们希望像我们这样拆分术语能有所帮助。

我们的第三个测试用例在多个目录中有多个包含，如图 17.2 所示：

- ./main 要求以下所有四个文件。
- ./top-left 不需要任何内容。
- ./top-right 要求 top-left 和 bottom-right。
- ./subdir/bottom-left 也要求 top-left 和 bottom-right。
- ./subdir/bottom-right 不需要任何内容。

主程序是：

![](img/ef0b32257c91306664f4afb70f15ec6f_245_0.png)

```
// main.js
const topLeft = require('./top-left')
const topRight = require('./top-right')
const bottomLeft = require('./subdir/bottom-left')
const bottomRight = require('./subdir/bottom-right')

const main = () => {
  const functions = [topLeft, topRight, bottomLeft, bottomRight]
  functions.forEach(func => {
    console.log(`${func('main')}`)
  })
}

module.exports = main
```

其他四个文件使用 require 和 module.exports 来获取所需内容。我们期望的输出是：

```
topLeft from main
topRight from main with topLeft from topRight and bottomRight from \
topRight
bottomLeft from main with topLeft from bottomLeft and bottomRight from \
bottomLeft
bottomRight from main
```

我们不处理循环依赖，因为 require 本身也不处理（第 13 章）。

### 17.2 我们如何查找依赖项？

要获取一个源文件的所有依赖项，我们解析它并提取所有对 require 的调用。基于我们对 Acorn¹ 的了解，执行此操作的代码相对简单：

```
import acorn from 'acorn'
import fs from 'fs'
import walk from 'acorn-walk'

const getRequires = (filename) => {
  const entryPointFile = filename
  const text = fs.readFileSync(entryPointFile, 'utf-8')
  const ast = acorn.parse(text)
  const requires = []
```

[^1]: https://github.com/acornjs/acorn

