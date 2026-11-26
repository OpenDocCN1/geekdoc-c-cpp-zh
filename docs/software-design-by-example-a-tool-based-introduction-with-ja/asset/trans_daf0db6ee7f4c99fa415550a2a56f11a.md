

```javascript
it('lays out a row of two blocks', async () => {
  const fixture = new Row(
    new Block(1, 1),
    new Block(2, 4)
  )
  assert.strictEqual(fixture.getWidth(), 3)
  assert.strictEqual(fixture.getHeight(), 4)
})

it('lays out a column of two blocks', async () => {
  const fixture = new Col(
    new Block(1, 1),
    new Block(2, 4)
  )
  assert.strictEqual(fixture.getWidth(), 2)
  assert.strictEqual(fixture.getHeight(), 5)
})

it('lays out a grid of rows of columns', async () => {
  const fixture = new Col(
    new Row(
      new Block(1, 2),
      new Block(3, 4)
    ),
    new Row(
      new Block(5, 6),
      new Col(
        new Block(7, 8),
        new Block(9, 10)
      )
    )
  )
  assert.strictEqual(fixture.getWidth(), 14)
  assert.strictEqual(fixture.getHeight(), 22)
})
```

```
> stjs@1.0.0 test /u/stja
> mocha */test/test-*.js -g "easy mode"

lays out in easy mode
  ✓ lays out a single unit block
  ✓ lays out a large block
  ✓ lays out a row of two blocks
  ✓ lays out a column of two blocks
  ✓ lays out a grid of rows of columns

5 passing (7ms)
```

![](img/ef0b32257c91306664f4afb70f15ec6f_159_0.png)

## 11.2 我们如何定位行和列？

现在我们知道了每个单元格的大小，就可以确定将其放置在哪里。假设我们从浏览器的左上角开始：之所以是上方，是因为我们从上到下布局页面；之所以是左方，是因为我们进行从左到右的布局。如果单元格是一个块，我们就将其放置在那里。另一方面，如果单元格是一行，我们先获取其高度，然后计算其下边缘为 y1 = y0 + height。接着，我们将第一个子元素的左下角放置在 (x0, y1)，第二个子元素放置在 (x0 + width0, y1)，依此类推（图 11.3）。同样，如果单元格是一列，我们将第一个子元素放置在 (x0, y0)，下一个放置在 (x0, y0 + height0)，依此类推。

```
export class PlacedBlock extends Block {
  constructor (width, height) {
    super(width, height)
    this.x0 = null
    this.y0 = null
  }

  place (x0, y0) {
    this.x0 = x0
    this.y0 = y0
  }

  report () {
    return {
      'block', this.x0, this.y0,
      this.x0 + this.width,
      this.y0 + this.height
    }
  }
}
```

而我们的列是：

```
export class PlacedCol extends Col {
  constructor (...children) {
    super(...children)
    this.x0 = null
    this.y0 = null
  }

  place (x0, y0) {
    this.x0 = x0
    this.y0 = y0
    let yCurrent = this.y0
    this.children.forEach(child => {
      child.place(x0, yCurrent)
      yCurrent += child.getHeight()
    })
  }

  report () {
    return [
      'col', this.x0, this.y0,
      this.x0 + this.getWidth(),
      this.y0 + this.getHeight(),
      ...this.children.map(child => child.report())
    ]
  }
}
```

而我们的行是：

```
export class PlacedRow extends Row {
  constructor (...children) {
    super(...children)
    this.x0 = null
    this.y0 = null
  }

  place (x0, y0) {
    this.x0 = x0
    this.y0 = y0
    const y1 = this.y0 + this.getHeight()
    let xCurrent = x0
    this.children.forEach(child => {
      const childY = y1 - child.getHeight()
      child.place(xCurrent, childY)
      xCurrent += child.getWidth()
    })
  }

  report () {
    return [
      'row', this.x0, this.y0,
      this.x0 + this.getWidth(),
      this.y0 + this.getHeight(),
      ...this.children.map(child => child.report())
    ]
  }
}
```

同样，我们编写并运行一些测试，以检查一切是否都按预期工作：

```
import assert from 'assert'

import {
  PlacedBlock as Block,
  PlacedCol as Col,
  PlacedRow as Row
} from './placed.js'

describe('places blocks', () => {
  it('places a single unit block', async () => {
    const fixture = new Block(1, 1)
    fixture.place(0, 0)
    assert.deepStrictEqual(
      fixture.report(),
      ['block', 0, 0, 1, 1]
    )
  })

  it('places a large block', async () => {
    const fixture = new Block(3, 4)
    fixture.place(0, 0)
    assert.deepStrictEqual(
      fixture.report(),
      ['block', 0, 0, 3, 4]
    )
  })

  it('places a row of two blocks', async () => {
    const fixture = new Row(
      new Block(1, 1),
      new Block(2, 4)
    )
    fixture.place(0, 0)
    assert.deepStrictEqual(
      fixture.report(),
      ['row', 0, 0, 3, 4,
        ['block', 0, 0, 1, 1],
        ['block', 1, 0, 3, 4]
      ]
    )
  })
})
```

```
> stjs@1.0.0 test /stjs
> mocha */test/test-*.js --grep "places blocks"

places blocks
✓ places a single unit block
✓ places a large block
✓ places a row of two blocks
✓ places a column of two blocks
✓ places a grid of rows of columns

5 passing (8ms)
```

## 11.3 我们如何渲染元素？

我们在方格纸上绘制了块，以便得出上述测试的预期答案。我们可以在软件中做类似的事情：创建一个由空格字符组成的“屏幕”，然后让每个块在正确的位置绘制自身。如果我们从树的根开始这样做，子块会覆盖其父块所做的标记，从而自动产生正确的外观（图 11.4）。（一个更

![](img/ef0b32257c91306664f4afb70f15ec6f_162_0.png)

高级版本的此方法称为 **Z缓冲**，它会跟踪每个像素的视觉深度，以便以三维方式绘制事物。）

我们模拟的屏幕只是一个字符的二维数组：

```
const makeScreen = (width, height) => {
  const screen = []
  for (let i = 0; i < height; i += 1) {
    screen.push(new Array(width).fill(' '))
  }
  return screen
}
```

我们将使用连续的小写字母来表示每个块，即根块将使用字母 a 绘制自身，而其子块将使用 b、c 等。

```
const draw = (screen, node, fill = null) => {
  fill = nextFill(fill)
  node.render(screen, fill)
  if ('children' in node) {
    node.children.forEach(child => {
      fill = draw(screen, child, fill)
    })
  }
  return fill
}

const nextFill = (fill) => {
  return (fill === null)
    ? 'a'
    : String.fromCharCode(fill.charCodeAt() + 1)
}
```

为了教导每种单元格如何渲染自身，我们需要从现有的每个类派生出一个新类，并为新类提供一个具有相同 **签名** 的 `render` 方法：

```
export class RenderedBlock extends PlacedBlock {
  render (screen, fill) {
    drawBlock(screen, this, fill)
  }
}
```

```
export class RenderedCol extends PlacedCol {
  render (screen, fill) {
    drawBlock(screen, this, fill)
  }
}
export class RenderedRow extends PlacedRow {
  render (screen, fill) {
    drawBlock(screen, this, fill)
  }
}
const drawBlock = (screen, node, fill) => {
  for (let ix = 0; ix < node.getWidth(); ix += 1) {
    for (let iy = 0; iy < node.getHeight(); iy += 1) {
      screen[node.y0 + iy][node.x0 + ix] = fill
    }
  }
}
```

这些 `render` 方法完全相同，因此我们让每个方法都调用一个执行实际工作的共享函数。如果我们要构建一个真正的布局引擎，更清晰的解决方案是回过头来创建一个名为 `Cell` 的类，带有这个 `render` 方法，然后从中派生出我们的 `Block`、`Row` 和 `Col` 类。一般来说，如果两个或多个类需要能够做某事，我们应该将该方法添加到它们的最低公共祖先中。

一旦我们有了渲染功能，更简单的测试就更容易阅读了，尽管我们仍然需要在纸上绘制事物来弄清楚复杂的测试：

```
it('renders a grid of rows of columns', async () => {
  const fixture = new Col(
    new Row(
      new Block(1, 2),
      new Block(3, 4)
    ),
    new Row(
      new Block(1, 2),
      new Block(3, 4),
      new Block(2, 3)
    )
  )
  fixture.place(0, 0)
  assert.deepStrictEqual(
    render(fixture),
    [
      'bdd',
      'bdd',
      'cdd',
      'cdd',
      'ehh',
      'ehh',
      'ehh',
      'ehh',
      'eig',
      'fig',
      'fig'
    ].join('\n')
  )
})
```

