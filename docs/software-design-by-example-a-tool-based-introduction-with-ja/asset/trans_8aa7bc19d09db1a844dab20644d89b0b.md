

图 13.2 和图 13.3 展示了我们迄今为止的加载器结构。我们可以使用这段代码进行测试：

```
const publicValue = 'public value'
const privateValue = 'private value'
const publicFunction = (caller) => {
  return `publicFunction called from ${caller}`
}

module.exports = { publicValue, publicFunction }
```

以及这个短程序来加载测试并检查其导出：

```
import loadModule from './../load-module-only.js'
const result = loadModule(process.argv[2])
console.log('result.publicValue is ${result.publicValue}')
console.log('result.privateValue is ${result.privateValue}')
console.log(result.publicFunction('main'))
```

```
node test-load-module-only.js small-module.js
```

完整文本用于 eval：
```
((module) => {const publicValue = 'public value'
const privateValue = 'private value'
const publicFunction = (caller) => {
  return `publicFunction called from ${caller}`
})
module.exports = { publicValue, publicFunction }
})(result)
result.publicValue is public value
result.privateValue is undefined
publicFunction called from main
```

## 13.3 我们需要处理循环依赖吗？

如果我们正在加载的代码加载了其他代码怎么办？我们可以将谁需要谁的网络可视化为有向图：如果 X 需要 Y，我们就从 X 画一条箭头到 Y。然而，与我们在第 10 章中遇到的有向无环图不同，这些图可以包含循环：如果 X 依赖于 Y，而 Y 直接或间接依赖于 X，我们就说存在循环依赖。这看起来可能毫无意义，但在插件架构中很容易出现：包含主程序的文件加载一个扩展，而该扩展调用定义在包含主程序的文件中的实用函数。

大多数编译型语言可以轻松处理循环依赖：它们将每个模块编译为低级指令，然后在运行任何内容之前链接这些指令以解析依赖关系（图 13.4）。但是，解释型语言通常在加载时运行代码，因此如果 X 正在加载 Y，而 Y 尝试调用 X，X 可能（完全）尚不存在。

![](img/ef0b32257c91306664f4afb70f15ec6f_193_0.png)

图 13.4：测试循环导入。

循环依赖在 Python¹ 中可以工作，但只能算是勉强。让我们创建两个名为 major.py 和 minor.py 的文件：

```python
# major.py

import minor

def top():
    print("top")
    minor.middle()

def bottom():
    print("bottom")

top()
```

```python
# minor.py

import major

def middle():
    print("middle")
    major.bottom()

major.bottom()
```

当我们从命令行运行 major.py 时，加载失败：

```
top
Traceback (most recent call last):
  File "major.py", line 3, in <module>
    import minor
  File "/u/stsj/module-loader/checking/minor.py", line 3, in <module>
    import major
  File "/u/stsj/module-loader/checking/major.py", line 12, in <module>
    top()
  File ".../stsj/module-loader/checking/major.py", line 7, in top
    minor.middle()
AttributeError: module 'minor' has no attribute 'middle'
```

但在交互式解释器中可以工作：

```
$ python
>>> import major
top
middle
bottom
```

JavaScript 中的等效测试也有两个文件：

```javascript
// major.js
// { const middle } = require('./minor')

const top = () => {
  console.log('top')
  middle()
}

const bottom = () => {
  console.log('bottom')
}

top()

module.exports = { top, bottom }
```

```javascript
// minor.js
const { bottom } = require('./major')

const middle = () => {
  console.log('middle')
  bottom()
}

module.exports = { middle }
```

它在命令行上失败：

```
top
middle
/u/stjs/module-loader/checking/minor.js:6
bottom()

TypeError: bottom is not a function
    at middle (/u/stjs/module-loader/checking/minor.js:6:3)
    at top (/u/stjs/module-loader/checking/major.js:6:3)
    at Object.<anonymous> (/u/stjs/module-loader/checking/major.js:13:1)
    at Module._compile (internal/modules/cjs/loader.js:1063:30)
    at Object.Module.extensions..js
(internal/modules/cjs/loader.js:1092:10)
    at Module.load (internal/modules/cjs/loader.js:928:32)
    at Function.Module._load (internal/modules/cjs/loader.js:769:14)
    at Function.executeUserEntryPoint [as runMain]
(internal/modules/run_main.js:72:12)
    at internal/main/run_main_module.js:17:47
```

在交互式解释器中也会失败（这更一致）：

```
$ node
> require('./major')
top
middle
/u/stjs/module-loader/checking/minor.js:6
bottom()

TypeError: bottom is not a function
    at middle (/u/stjs/module-loader/checking/minor.js:6:3)
    at Object.<anonymous> (/u/stjs/module-loader/checking/major.js:6:3)
    at Object.<anonymous> (/u/stjs/module-loader/checking/major.js:13:1)
    at Module._compile (internal/modules/cjs/loader.js:1063:30)
    at Object.Module.extensions..js
(internal/modules/cjs/loader.js:1092:10)
    at Module.load (internal/modules/cjs/loader.js:928:32)
    at Function.Module._load (internal/modules/cjs/loader.js:769:14)
    at Module.require (internal/modules/cjs/loader.js:952:19)
    at require (internal/modules/cjs/helpers.js:88:18)
    at [stdin]:1:1
```

因此，我们不会尝试处理循环依赖。但是，我们会检测它们并生成一条合理的错误消息。

> ### import 与 require
> 
> 循环依赖在 JavaScript 的 import 语法中可以工作，因为我们可以分析文件以确定谁需要什么，将所有内容加载到内存中，然后解析依赖关系。我们无法对基于 require 的代码这样做，因为有人可能会创建一个别名并通过该别名调用 require，或者对包含 require 调用的字符串求值。（当然，他们也可以对 import 的函数版本做这些事情。）

## 13.4 一个模块如何加载另一个模块？

虽然我们不会处理循环依赖，但模块确实需要能够加载其他模块。为了实现这一点，我们需要为模块提供一个名为 `require` 的函数，以便它在加载时调用。与第 12 章一样，这个函数会检查缓存，看看请求的文件是否已经加载。如果没有，它会加载并保存；无论如何，它都会返回结果。

我们的代码需要小心如何标识文件，以便能够检测使用不同名称的重复加载尝试。例如，假设 `major.js` 加载了 `subdir/first.js` 和 `subdir/second.js`。当 `subdir/second.js` 加载 `./first.js` 时，我们的系统需要意识到它已经有那个文件了，尽管路径看起来不同。我们将使用 **绝对路径** 作为缓存键，以便每个文件都有一个唯一且可预测的键。

为了减少混淆，我们将把我们的函数命名为 `need` 而不是 `require`。为了在模块加载时使缓存可用，我们将把它作为 `need` 的一个属性。（请记住，在 JavaScript 中，函数只是另一种对象；每个函数会自动获得几个属性，我们随时可以添加更多。）由于我们使用内置的 Map 类作为缓存，`need` 的完整实现只有 15 行长：

```
import path from 'path'
import loadModule from './load-module.js'
const need = (name) => {
  const absPath = path.resolve(name)
  if (!need.cache.has(absPath)) {
    const contents = loadModule(absPath, need)
    need.cache.set(absPath, contents)
  }
  return need.cache.get(absPath)
}
need.cache = new Map()
export default need
```

我们现在需要修改 LoadModule，使其将我们的函数 need 作为参数。（同样，为了清晰起见，我们的模块将调用 need('something.js') 而不是 require('something')。）让我们用同一个不需要其他任何东西的小模块进行测试，以确保我们没有弄坏任何东西：

```
import need from './need'
const small = need('./small-module.js')
console.log('small.publicValue is ${small.publicValue}')
console.log('small.privateValue is ${small.privateValue}')
console.log(small.publicFunction('main'))
```

完整文本用于 eval：
```
((module, need) => {
const publicValue = 'public value'

const privateValue = 'private value'

const publicFunction = (caller) => {
return `publicFunction called from ${caller}`
}

module.exports = { publicValue, publicFunction }
})(result, need)
small.publicValue is public value
small.privateValue is undefined
publicFunction called from main
```

如果我们用一个 *确实* 加载其他东西的模块进行测试呢？

```
import need from './need'
const small = need('./small-module.js')
const large = (caller) => {
console.log(`large from ${caller}`)
small.publicFunction(`${caller} to large`)
}
export default large
```

```
import need from './need.js'
const large = need('./large-module.js')
console.log(large('main'))
```

完整文本用于 eval：
```
((module, need) => {
import need from './need'
const small = need('./small-module.js')
```

