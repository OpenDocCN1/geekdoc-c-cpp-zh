

我们发现自己的测试难以理解，这表明我们应该做更多的测试。我们很容易得到错误的结果并说服自己它实际上是正确的；这种确认偏差在软件开发中非常常见。

## 11.4 如何让元素自动换行以适应？

浏览器与印刷页面之间最大的区别之一是，浏览器中的文本会随着窗口大小调整而自动换行。（如今的另一个区别是，印刷页面不会监视我们，尽管无疑有人正在为此努力。）

要为我们的布局引擎添加换行功能，假设我们固定了一行的宽度。如果子元素的总宽度大于行的宽度，布局引擎就需要让子元素换行。这假设列可以根据需要变得足够大，即我们可以垂直增长以弥补水平空间有限的不足。它还假设行的所有子元素都不宽于行的宽度；我们将在练习中探讨当它们不满足此条件时会发生什么。

我们的布局引擎通过转换树来管理换行。块的高度和宽度是固定的，所以它们保持不变。列也是如此，但由于它们可能有需要换行的子元素，表示列的类需要一个新方法：

```
export class WrappedBlock extends PlacedBlock {
  wrap () {
    return this
  }
}

export class WrappedCol extends PlacedCol {
  wrap () {
    const children = this.children.map(child => child.wrap())
    return new PlacedCol(...children)
  }
}
```

行承担所有繁重的工作。每个原始行都被替换为一个新行，该新行包含一个单列，其中有一个或多个行，每个行都是一行“换行单元格”（图 11.5）。当所有内容都能放在单行上时，这种替换是不必要的，但每次都编写执行此操作的代码是最简单的；我们将在练习中探讨如何使其更高效。

![](img/ef0b32257c91306664f4afb70f15ec6f_165_0.png)

图 11.5：通过引入新行和新列来换行。

我们新的可换行行的构造函数接受固定宽度，后跟子元素，并在被询问其大小时返回该固定宽度：

```
export class WrappedRow extends PlacedRow {
  constructor (width, ...children) {
    super(...children)
    assert(width >= 0,
      'Need non-negative width')
    this.width = width
  }

  getWidth () {
    return this.width
  }
}
```

换行将行的子元素放入桶中，然后将桶转换为一个由列组成的行，该列由行组成：

```
wrap () {
    const children = this.children.map(child => child.wrap())
    const rows = [ ]
    let currentRow = [ ]
    let currentX = 0

    children.forEach(child => {
        const childWidth = child.getWidth()
        if ((currentX + childWidth) <= this.width) {
            currentRow.push(child)
            currentX += childWidth
        } else {
            rows.push(currentRow)
            currentRow = [child]
            currentX = childWidth
        }
    })

    rows.push(currentRow)

    const newRows = rows.map(row => new PlacedRow(...row))
    const newCol = new PlacedCol(...newRows)
    return new PlacedRow(newCol)
}
```

我们再次带来所有先前的测试，并编写一些新测试来测试我们添加的功能：

```
it('wrap a row of two blocks that do not fit on one row', async () => {
    const fixture = new Row(
        3,
        new Block(2, 1),
        new Block(2, 1)
    )
    const wrapped = fixture.wrap()
    wrapped.place(0, 0)
    assert.deepStrictEqual(
      wrapped.report(),
      [
        ['row', 0, 0, 2, 2,
          ['col', 0, 0, 2, 2,
            ['row', 0, 0, 2, 1,
              ['block', 0, 0, 2, 1]
            ],
            ['row', 0, 1, 2, 2,
              ['block', 0, 1, 2, 2]
            ]
          ]
        ]
      ]
    )
  })
})
```

```
> stjs@0.1.0 test /u/stjs
> mocha #/test/test-*.js "-g" "wraps blocks"

wraps blocks
✓ wraps a single unit block
✓ wraps a large block
✓ wrap a row of two blocks that fit on one row
✓ wraps a column of two blocks
✓ wrap a grid of rows of columns that all fit on their row
✓ wraps a row of two blocks that do not fit on one row
✓ wrap multiple blocks that do not fit on one row

7 passing (10ms)
```

## 里氏替换原则

我们之所以能够像这样重用测试，是因为里氏替换原则，该原则指出，应该可以用派生类的对象替换程序中的对象而不会破坏任何东西。为了满足这一原则，新代码必须处理与旧代码相同的输入集，尽管它也可能能够处理更多输入。反之，其输出必须是旧代码所产生输出的子集，以便下游组件不会感到惊讶。以这种方式思考会导致一种称为“按契约设计”的方法论。

## 11.5 我们将支持哪个 CSS 子集？

终于到了为包含文本的页面设置样式的时候了。我们最终的 HTML 子集与之前一样，包含行、列和文本块。每个文本块有一行或多行文本；行数决定块的高度，最长行的长度决定其宽度。

行和列可以像真实 HTML 中一样具有 **属性**，每个属性必须有一个带引号的单个值。行不再采用固定宽度；相反，我们将使用我们的小型 CSS 子集来指定宽度。这三个类加起来只有 40 多行代码：

```
export class DomBlock extends WrappedBlock {
  constructor (lines) {
    super()
    this.lines = lines
    this.tag = 'text'
    this.rules = null
  }

  getWidth () {
    return Math.max(...this.lines.split('\n').map(line => line.length))
  }

  findRules (css) {
    this.rules = css.findRules(this)
  }
}

export class DomCol extends WrappedCol {
  constructor (attributes, ...children) {
    super(...children)
    this.attributes = attributes
    this.tag = 'col'
    this.rules = null
  }

  findRules (css) {
    this.rules = css.findRules(this)
    this.children.forEach(child => child.findRules(css))
  }
}

export class DomRow extends WrappedRow {
  constructor (attributes, ...children) {
    super(0, ...children)
    this.attributes = attributes
    this.tag = 'row'
    this.rules = null
  }

  findRules (css) {
    this.rules = css.findRules(this)
    this.children.forEach(child => child.findRules(css))
  }
}
```

我们将使用正则表达式来解析 HTML（尽管如我们在第 8 章中解释的，这是一种罪过⁷）。我们解析器的主体是：

```
import assert from 'assert'
import {
  DomBlock,
  DomCol,
  DomRow
} from './micro-dom.js'

const TEXT_AND_TAG = /(<[^>]*)(<[^>]*>)(.*)\/$/ms
const TAG_AND_ATTR = /<([^>]+)([^>]*)>/
const KEY_AND_VALUE = /\s*(\w+)="([^"]*)"\s*/g

const parseHTML = (text) => {
  const chunks = chunkify(text.trim())
  assert(isElement(chunks[0]),
    'Must have enclosing outer node')
  const node = makeNode(chunks[0])
  assert(remainder.length === 0,
    'Cannot have dangling content')
  return node
}

const chunkify = (text) => {
  const raw = []
  while (text) {
    const matches = text.match(TEXT_AND_TAG)
    if (!matches) {
      break
    }
    raw.push(matches[1])
    raw.push(matches[2])
    text = matches[3]
  }
  if (text) {
    raw.push(text)
  }
  const nonEmpty = raw.filter(chunk => (chunk.length > 0))
  return nonEmpty
}

const isElement = (chunk) => {
  return chunk && (chunk[0] === '<')
}

export default parseHTML
```

而完成大部分工作的两个函数是：

```
const makeNode = (chunks) => {
  assert(chunks.length > 0,
    'Cannot make nodes without chunks')

  if (!isElement(chunks[0])) {
    return [new DomBlock(chunks[0]), chunks.slice(1)]
  }

  const node = makeOpening(chunks[0])
  const closing = `</${node.tag}>`

  let remainder = chunks.slice(1)
  let child = null
  while (remainder && (remainder[0] !== closing)) {
    [child, remainder] = makeNode(remainder)
    node.children.push(child)
  }
}
```

