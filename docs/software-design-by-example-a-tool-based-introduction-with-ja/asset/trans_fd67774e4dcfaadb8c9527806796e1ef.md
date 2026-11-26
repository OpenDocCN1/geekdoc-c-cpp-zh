

![](img/ef0b32257c91306664f4afb70f15ec6f_251_0.png)

图 17.5: 将片段和模块组装以创建包。

```
const initialize = (creators) => {
// /u/stjs/stjs/module-bundler/simple/main.js
creators.set('/u/stjs/stjs/module-bundler/simple/main.js',
  (module, require) => {
    const other = require('./other')
    console.log(other)
  }
})

const main = () => {
  console.log('main')
}

module.exports = main
}
// /u/stjs/stjs/module-bundler/simple/other.js
creators.set('/u/stjs/stjs/module-bundler/simple/other.js',
  (module, require) => {
    const other = (caller) => {
      return `other called from ${caller}`
    }
    module.exports = other
  }
})
```

然后加载结果并调用 initialize：

```
Map(2) {
  '/u/stjs/module-bundler/simple/main.js' => [Function (anonymous)],
  '/u/stjs/module-bundler/simple/other.js' => [Function (anonymous)]
}
```

## 17.4 文件如何互相访问？

迄今为止我们构建的代码并未创建我们的导出；相反，它构建了一个可创建我们所请求内容的函数查找表。具体来说，我们有：

- 从绝对文件名到创建模块导出的函数的查找表；
- 从导入者的绝对文件名到存储所需文件按原文写出的名称及其绝对文件名的对的查找表；以及

![](img/ef0b32257c91306664f4afb70f15ec6f_252_0.png)

- 一个入口点。

要将其转化为我们想要的内容，我们必须查找与入口点关联的函数并运行它，向其传递一个空模块对象和下面将描述的 `require` 函数，然后获取它添加到该模块对象中的 `exports`。我们对 `require` 的替代只允许接受一个参数（因为 JavaScript 的 `require` 只接受一个参数）。然而，它实际上需要四样东西：用户 `require` 调用的参数、发出调用的文件的绝对路径，以及上面描述的两个查找表。这两个表不能是全局变量，因为可能存在名称冲突：无论我们将它们命名为什么，用户可能已经给一个变量取了相同的名字。

如同在第 13 章中一样，我们使用闭包来解决这个问题。结果可能是本书中最难理解的代码，因为它有许多抽象层级。首先，我们编写一个函数，接受两个表作为参数，并返回一个接受标识该模块的绝对路径的函数。当该函数被调用时，它会创建并返回一个接受模块内局部路径并返回导出的函数。这些包装层中的每一层都为我们记住更多信息（图 17.6），但我们不会假装追踪起来很容易。

我们还需要第三种结构：一个用于已加载模块的缓存。将所有内容组合在一起，我们有：

```
import fs from 'fs'
import path from 'path'

import transitiveClosure from './transitive-closure.js'

const HEAD = 'const creators = new Map()'
const cache = new Map()

const makeRequire = (absPath) => {
    return (localPath) => {
        const actualKey = translate[absPath][localPath]
        if (!cache.has(actualKey)) {
            const m = {}
            creators.get(actualKey)(m)
            cache.set(actualKey, m.exports)
        }
        return cache.get(actualKey)
    }
}

const initialize = (creators) => {
```

```
const TAIL = `
initialize(creators)
`

const makeProof = (entryPoint) => `
const start = creators.get('${entryPoint}')
const m = {}
start(m)
m.exports()
`

const createBundle = (entryPoint) => {
  entryPoint = path.resolve(entryPoint)
  const table = transitiveClosure(entryPoint)
  const translate = `const translate = ${JSON.stringify(table, null, 2)}`
  const creators = Object.keys(table).map(filename => makeCreator(filename))
  return `
${translate},
${HEAD},
...${creators},
${TAIL},
${proof.join('\n')}
`
}

const makeCreator = (filename) => {
  const key = path.resolve(filename)
  const source = fs.readFileSync(filename, 'utf-8')
  const func = `(module, require = ${makeRequire(`${key}`)}) => { ${source} }`
  const entry = `creators.set('${key}', ${func})`
  return `// ${key}\n${entry}\n`
}

export default createBundle
```

这段代码难以阅读，因为我们必须区分输出中正在打印的内容与当前正在执行的内容，并且因为为了安全地捕获变量所需的嵌套层级。做到这一点所花费的时间，比我们迄今所见的任何内容（除了第 3 章中的 Promise）每行完成代码的时间都要多。然而，这全都是内在复杂性：任何做 `require` 所做之事的东西都将同样复杂。

为了证明我们的代码有效，我们将查找第一个文件中的函数 `main` 并调用它。（如果我们在浏览器中加载，我们会将导出捕获到变量中以供以后使用。）首先，我们创建打包文件：

```
echo '
test -create-bundle.js single/main.js >> bundle-single.js
```

```
const translate = {
  "/u/stjs/stjs/module-bundler/single/main.js": {}
}
const creators = new Map()
const cache = new Map()
```

```
const makeRequire = (absPath) => {
  return (localPath) => {
    const actualKey = translate[absPath][localPath]
    if (!cache.has(actualKey)) {
      const m = {}
      creators.get(actualKey)(m)
      cache.set(actualKey, m.exports)
    }
    return cache.get(actualKey)
  }
}

const initialize = (creators) => {
  // /u/stjs/stjs/module-bundler/single/main.js
  creators.set('/u/stjs/stjs/module-bundler/single/main.js',
    (module, require) => {
      require = makeRequire('/u/stjs/stjs/module-bundler/single/main.js')
      const main = () => {
        console.log('in main')
      }
      module.exports = main
    }
  )
}

initialize(creators)

const start = creators.get('/u/stjs/stjs/module-bundler/single/main.js')
const m = {}
start(m)
m.exports()
```

然后我们运行它：

```
in main
```

为了打印一行花费了大量工作，但我们构建的内容应该也适用于其他文件。

带有 main 和 other 的两文件情况有效：

```
const translate = {
  '/u/stjs/stjs/module-bundler/simple/main.js': {
    './other': '/u/stjs/stjs/module-bundler/simple/other.js'
  },
  '/u/stjs/stjs/module-bundler/simple/other.js': {}
}

const creators = new Map()
const cache = new Map()

const makeRequire = (absPath) => {
  return (localPath) => {
    const actualKey = translate[absPath][localPath]
    if (!cache.has(actualKey)) {
      const m = {}
      creators.get(actualKey)(m)
      cache.set(actualKey, m.exports)
    }
    return cache.get(actualKey)
  }
}
```

```
const initialize = (creators) => {
  // /u/stjs/stjs/module-bundler/simple/main.js
  creators.set('/u/stjs/stjs/module-bundler/simple/main.js',
    (module, require) => {
      const other = require('./other')
      const main = () => {
        console.log(other('main'))
      }
      module.exports = main
    }
  )
}
// /u/stjs/stjs/module-bundler/simple/other.js
creators.set('/u/stjs/stjs/module-bundler/simple/other.js',
  (module, require) => {
    const other = (caller) => {
      return `other called from ${caller}`
    }
    module.exports = other
  }
)
initialize(creators)

const start = creators.get('/u/stjs/stjs/module-bundler/simple/main.js')
const m = {}
start(m)
m.exports()
```

```
other called from main
```

以及我们最复杂的带有 main 和另外四个文件的测试也有效：

```
topLeft from main
topRight from main with topLeft from topRight and bottomRight from \
topRight
bottomLeft from main with topLeft from bottomLeft and bottomRight from \
bottomLeft
bottomRight from main
```

## 17.5 练习

### 使用测试驱动开发

假设我们想要压缩文件备份系统（第 5 章）中存储的文件，而不是原样复制它们。在添加此功能之前，你会编写哪些测试，以确保实现后能正确工作？

### 查找导入依赖

修改依赖查找器，使其使用 `import` 语句而不是 `require` 调用。

### 使用哈希跟踪文件

修改依赖查找器，通过哈希文件而不是依赖路径来跟踪文件，以便如果同一个文件从两个位置被 require，只加载一份副本。

### 使用异步文件操作

修改依赖查找器，使用 `async` 和 `await` 而不是同步文件操作。

### 单元测试传递闭包

使用 Mocha 和 `mock-fs` 为查找文件需求传递闭包的工具编写单元测试。（不要在模拟文件系统中解析 JavaScript 文件，而是让每个文件仅包含其依赖的文件名列表。）

### 导出多个函数

为模块打包器创建测试用例，其中文件导出多个函数，并修复这些测试用例发现的模块打包器中的任何错误。

### 检查完整性

编写一个函数，检查传递闭包例程返回的数据结构的完整性，即确保每个交叉引用都能正确解析。

### 记录模块加载

- 1. 编写一个名为 `logLoad` 的函数，接受模块名作为参数，并使用 `console.error` 打印一条消息，表明该模块已加载。
- 2. 修改打包生成器，插入对该函数的调用，以在实际加载模块时报告。

### 追踪执行

追踪在完整打包中调用 `main` 函数时所调用的每个函数的执行。

