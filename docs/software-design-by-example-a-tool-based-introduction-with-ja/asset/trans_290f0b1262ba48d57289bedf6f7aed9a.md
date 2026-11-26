

## 字面文本

添加一个指令 `<div z-literal="true">...</div>`，它会原样复制封闭的文本，而不解释或展开其中包含的任何指令。（编写模板展开器的文档时需要这样的指令。）

## 包含其他文件

- 1. 添加一个指令 `<div z-include="filename.html"/>`，在正在处理的文件中包含另一个文件。
- 2. 应该先处理被包含的文件并将结果复制到包含文件中，还是应该先复制文本再进行处理？这对变量求值的方式有什么不同？

## HTML 片段

添加一个指令 `<div z-snippet="variable">...</div>`，将一些文本保存在变量中，以便稍后显示。例如：

```
```html
<html>
<body>
<div z-snippet="prefix"><strong>Important:</strong></div>
<p>Expect three items</p>
<ul>
<li z-loop="item:names">
<span z-var="prefix"><span z-var="item"/></li>
</ul>
</body>
</html>
```
```

这将在列表中的每个项目之前以粗体打印单词“重要：”。

## YAML 标头

修改模板展开器以处理正在处理的页面中 YAML 标头定义的变量。例如，如果页面是：

```
---
name: "Dorothy Johnson Vaughan"
---
<html>
<body>
<p><span z-var="name"/></p>
</body>
</html>
```

这将创建一个包含给定名称的段落。

## 展开所有文件

编写一个程序 `expand-all.js`，它接受两个目录名作为命令行参数，通过展开第一个目录或其子目录中找到的所有 HTML 文件，在第二个目录中构建一个网站。

## 计数循环

添加一个指令 `<div z-index="indexName" z-limit="limitName">...</div>`，它从零循环到变量 `limitName` 的值，并将当前迭代索引放在 `indexName` 中。

## 辅助函数

- 1. 修改 Expander，使其接受一个名为 auxiliaries 的额外参数，其中包含零个或多个命名函数：

```
const expander = new Expander(root, vars, {
  max: Math.max,
  trim: (x) => x.trim()
})
```

- 2. 添加一个指令 `<span z-call="functionName" z-args="var,var"/>`，它在 auxiliaries 中查找函数，并使用给定的变量作为参数调用它。

## 构建管理器

定义的术语：自动变量，构建管理器，构建配方，构建规则，构建目标，编译型语言，图中的循环，依赖，有向无环图，驱动程序，解释型语言，链接（程序），模式规则，可运行文档，构建状态，模板方法模式，拓扑顺序

假设我们使用页面模板系统来创建网站（第 9 章）。如果我们更改单个页面，工具应该处理它，但不应浪费时间处理其他页面。另一方面，如果我们更改模板，工具应该意识到网站中的每个页面都可能受到影响，并自动重新处理所有页面。

根据文件之间的依赖关系选择要采取的操作是一种常见模式。例如，用 C 和 Java 等 **编译型语言** 编写的程序在运行之前必须被处理成较低级别的形式。事实上，处理通常分为两个阶段：将每个源文件编译成某种中间形式，然后将编译后的模块相互以及与库 **链接** 以创建可运行程序（图 10.1）。如果源文件未更改，则在链接之前无需重新编译它。

![](img/ef0b32257c91306664f4afb70f15ec6f_137_0.png)

图 10.1：编译源文件并链接生成的模块。

- 1 https://www.gnu.org/software/make/
- 2 https://www.npmjs.com/package/babel
- 3 https://jakajs.com/

![](img/ef0b32257c91306664f4afb70f15ec6f_138_0.png)

图 10.2：构建管理器如何查找并遵循依赖关系。

### 10.1 构建管理器包含什么？

构建管理器的输入是一组规则，每个规则都有：

- 目标，即要更新的文件；
- 一些依赖项，即该文件所依赖的事物；以及
- 一个配方，用于指定如果目标相对于其依赖项过时，如何更新目标。

一个规则的目标可以是另一个规则的依赖项，因此文件之间的关系形成一个有向无环图或 DAG（图 10.2）。该图是有向的，因为“A 依赖于 B”是单向关系；它不能包含循环（或环），因为如果某事依赖于它自己，我们就永远无法完成更新。如果目标比其任何依赖项都旧，我们就说该目标已过时。发生这种情况时，我们使用配方将其更新为最新状态。

我们的构建管理器必须：

- 1. 读取包含规则的文件。
- 2. 构建依赖图。
- 3. 找出哪些目标已过时。
- 4. 构建这些目标，确保在构建任何依赖于它们的东西之前先构建它们。

> **拓扑顺序**
> 
> 图的拓扑排序会安排节点，使每个节点都出现在其依赖的所有内容之后。例如，如果 A 同时依赖于 B 和 C，那么 (B, C, A) 和 (C, B, A) 都是该图的有效拓扑顺序。

### 10.2 我们应该从哪里开始？

我们将把规则存储在如下 YAML 文件中：

```
- target: A
  deps:
  - B
  - C
  recipes:
  - 'update A from B and C'
- target: B
  deps:
  - C
  recipes:
  - "update B from C"
- target: C
  deps: []
  recipes: []
```

我们也同样可以使用 JSON，但使用 CSV 就没有意义了：规则具有嵌套结构，而 CSV 并不特别优雅地表示嵌套。

我们将分阶段创建构建管理器，因此首先编写一个简单的驱动程序，它加载一个 JavaScript 源文件，创建该文件导出的任何类的对象，并使用其余命令行参数运行该对象的 .build 方法：

```
const main = async () => {
const BuilderClass = (await import(process.argv[2])).default
const builder = new BuilderClass(...process.argv.slice(3))
try {
builder.build()
} catch (err) {
console.error('Build failed:', err)
}
}
main()
```

我们在第 4 章中也使用 import 函数来动态加载文件。在这种情况下，它只为我们节省了几行代码，但我们将在未来章节中为更大的程序使用这种通用驱动程序的想法。

为了与我们的驱动程序配合使用，我们的构建管理器的每个版本都必须是满足两个要求的类：

- 1. 其构造函数必须将配置文件作为参数。
- 2. 它必须提供一个不需要参数的 build 方法。

build 方法必须从配置文件创建一个图，检查它不包含任何循环，然后运行更新过时目标所需的任何命令。就像我们在第 9 章构建了一个通用访问者类一样，我们可以为构建管理器构建一个通用基类，它按此顺序执行这些步骤，而不实际实现其中任何一个：

```
import assert from 'assert'
class SkeletonBuilder {
constructor (configFile) {
this.configFile = configFile
}
build () {
this.loadConfig()
this.buildGraph()
this.checkCycles()
this.run()
}
loadConfig () {
assert(false, 'not implemented')
}
buildGraph () {
assert(false, 'not implemented')
}
checkCycles () {
assert(false, 'not implemented')
}
run () {
assert.fail('run method not implemented')
}
}
export default SkeletonBuilder
```

![](img/ef0b32257c91306664f4afb70f15ec6f_140_0.png)

图 10.3：模板方法模式在行动中。

这是 **模板方法** 设计模式的一个示例：父类定义步骤的顺序，子类填充它们（图 10.3）。这种设计模式确保每个子类按相同的顺序执行相同的操作，即使具体做法因情况而异。

我们通常会同时实现 build 方法所需的所有方法；在这里，我们将逐个编写它们，以便更容易跟进不断发展的代码。loadConfig 方法在构建器对象构建过程中加载配置文件：

```
import assert from 'assert'
import fs from 'fs'
import yaml from 'js-yaml'

import SkeletonBuilder from './skeleton-builder.js'

class ConfigLoader extends SkeletonBuilder {
loadConfig () {
this.config = yaml.safeLoad(fs.readFileSync(this.configFile, 'utf-8'))
```

