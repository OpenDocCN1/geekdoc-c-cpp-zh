

```javascript
// Test.
const program = 'const value = 2
const double = (x) => {
  const y = 2 * x
  return y
}
const result = double(value)
console.log(result)
.
const ast = acorn.parse(program, { locations: true })
const walker = new VariableWalker(ast)
const accumulator = []
walker.walk(accumulator)
console.log('definitions are', accumulator)
```

其输出为：

```
definitions are [ 'value', 'double', 'x', 'y', 'result' ]
```

我们认为，这种实现访问者模式的方法比依赖回调的方法更易于理解和扩展，但这可能只是我们背景和经验的反映。与代码风格一样，最重要的是保持一致性：如果我们在某处使用类来实现访问者模式，那么就应该在所有地方都这样实现。

## 14.5 AST 遍历器还可以如何工作？

解决此问题的第三种方法使用 **Iterator** 设计模式。与其将计算带到节点上，不如让迭代器返回结构中的元素以供处理（图 14.3）。一种思考方式是：访问者模式封装了递归，而迭代器将一切变成循环。

我们可以在 JavaScript 中使用 **生成器函数** 来实现迭代器模式。如果使用 `function *`（带星号）而不是 `function` 声明函数，则可以使用 `yield` 关键字返回值并暂停处理，以便稍后恢复。`yield` 的结果是一个包含值和标志的两部分结构，该标志显示处理是否完成：

```
function * threeWords () {
  yield 'first'
  yield 'second'
  yield 'third'
}

const gen = threeWords()
console.log(gen.next())
console.log(gen.next())
console.log(gen.next())
console.log(gen.next())
```

{ value: 'first', done: false }
{ value: 'second', done: false }
{ value: 'third', done: false }
{ value: undefined, done: true }

![](img/ef0b32257c91306664f4afb70f15ec6f_209_0.png)

图 14.3：使用迭代器模式在树中查找节点。

另一个示例，这个生成器接受一个字符串并逐个生成其元音：

```
function * getVowels (text) {
  for (const char of text) {
    if ('AEIOUaeiou'.includes(char)) {
      yield char
    }
  }
}

const test = 'this is a test'
const gen = getVowels(test)
let current = gen.next()
while (!current.done) {
  console.log(current.value)
  current = gen.next()
}
```

i
i
a
a

生成器函数并不会实际生成任何东西；相反，它创建一个对象，我们可以反复向其请求值。这使我们能够同时让多个生成器运行。

与使用 while 循环相比，使用 for...of 更为常见，它知道如何与生成器一起工作：

```
for (const vowel of getVowels(test)) {
    console.log(vowel)
}
```

最后，正如 `function *` 表示“这是一个生成器函数”，`yield *` 表示“逐个生成嵌套生成器的值”。我们可以使用它来遍历不规则结构，例如嵌套数组：

```
function * getNodes (here) {
    if (typeof here === 'string') {
        yield here
    } else if (Array.isArray(here)) {
        for (const child of here) {
            yield * getNodes(child)
        }
    } else {
        throw new Error('unknown type "${typeof here}"')
    }
}

const nested = ['first', ['second', 'third']]
for (const value of getNodes(nested)) {
    console.log(value)
}
```

让我们使用生成器来统计程序中各种类型表达式的数量。访问每个节点的生成器函数如下：

```
function * getNodes (node) {
    if (node && typeof node === 'object' && ('type' in node)) {
        yield node
        for (const key in node) {
            if (Array.isArray(node[key])) {
                for (const child of node[key]) {
                    yield * getNodes(child)
                }
            } else if (typeof node[key] === 'object') {
                yield * getNodes(node[key])
            }
        }
    }
}
```

使用它的程序如下：

```
const ast = acorn.parse(program, { locations: true })
const result = {}
for (const node of getNodes(ast)) {
    if (node.type == 'BinaryExpression') {
        if (node.operator in result) {
            result[node.operator] += 1
        } else {
            result[node.operator] = 1
        }
    }
}
}
console.log("counts are ", result)
```

counts are { '*': 2, '*': 1 }

生成器是解决许多棘手问题的简洁方案，但我们发现使用生成器检查变量标识符比使用基于类的访问者模式更困难，因为我们希望累积违规行为以便稍后报告。同样，这可能更多反映了我们的习惯，而非任何内在特性；与编码风格一样，最重要的是保持一致性。

## 14.6 我们还可以进行哪些分析？

作为最后一个示例，考虑在深层嵌套的类层次结构中跟踪哪些方法在哪里定义的问题。（此问题在本书后面的一些章节中出现：我们编写了如此多的类，为了教学目的而逐步扩展其前身，以至于我们失去了对定义位置的追踪。）要创建方法定义表，我们首先需要查找层次结构中最后一个类的祖先：

```
import assert from 'assert'
import acorn from 'acorn'
import fs from 'fs'
import path from 'path'
import walk from 'acorn-walk'

class FindAncestors {
  find (dirname, filename, className) {
    return this.traceAncestry(dirname, filename, className, [])
  }

  traceAncestry (dirname, filename, className, accum) {
    const fullPath = path.join(dirname, filename)
    const program = fs.readFileSync(fullPath, 'utf-8')
    const options = { locations: true, sourceType: 'module' }
    const ast = acorn.parse(program, options)
    const classDef = this.findClassDef(filename, ast, className)
    accum.push({ filename, className, classDef })
    const ancestorName = this.getAncestor(classDef)
    if (ancestorName == null) {
      return accum
    }
    const ancestorFile = this.findImport(filename, ast, ancestorName)
    return this.traceAncestry(dirname, ancestorFile, ancestorName, accum)
  }
}

export default FindAncestors
```

查找类定义是对我们已完成工作的简单扩展：

```javascript
findClassDef (filename, ast, className) {
  const state = []
  walk.simple(ast, {
    ClassDeclaration: (node, state) => {
      if ((node.id.type === 'Identifier') &&
          (node.id.name === className)) {
        state.push(node)
      }
    },
    null, state)
  assert(state.length === 1,
    `No definition for ${className} in ${filename}`)
  return state[0]
}
```

要测试此代码，我们从这三个短文件中的最后一个开始：

```javascript
class Upper {
  constructor () {
    this.name = 'upper'
  }

  report () {
    console.log(this.modify(this.name))
  }

  modify (text) {
    return text.toUpperCase()
  }
}

module.exports = Upper
```

```javascript
import Upper from './upper.js'

class Middle extends Upper {
  constructor () {
    super()
    this.range = 'middle'
  }

  modify (text) {
    return `** ${super.modify(text)} **`
  }
}

export default Middle
```

```javascript
import Middle from './middle.js'

class Lower extends Middle {
  report () {
    console.log(this.additional())
  }

  additional () {
    return 'lower'
  }
}
```

export default Lower

Lower in lower.js
Middle in ./middle.js
Upper in ./upper.js

好。我们可以恢复继承链。查找方法定义也很简单：

```
import FindAncestors from './find-ancestors.js'

class FindMethods extends FindAncestors {
  find (dirname, filename, className) {
    const classes = super.find(dirname, filename, className)
    classes.forEach(record => {
      record.methods = this.findMethods(record.classDef)
    })
    return classes
  }

  findMethods (classDef) {
    return classDef.body.body
      .filter(item => item.type == 'MethodDefinition')
      .map(item => {
        if (item.kind === 'constructor') {
          return 'constructor'
        } else if (item.kind === 'method') {
          return item.key.name
        } else {
          return null
        }
      })
      .filter(item => item !== null)
  }
}

export default FindMethods
```

最后，我们可以打印一个 **Markdown** 格式的表格，显示哪些方法在哪个类中定义：

| 方法 | Upper | Middle | Lower |
| ------ | ----- | ------ | ----- |
| additional | . | . | X |
| constructor | X | X | X |
| modify | X | X | . |
| report | X | . | X |

呈现效果如下：

| 方法 | Upper | Middle | Lower |
| :--- | :--- | :--- | :--- |
| additional | . | . | X |
| constructor | X | X | X |
| modify | X | X | . |
| report | X | . | X |

这在我们的玩具示例中可能似乎毫无意义，但当我们

