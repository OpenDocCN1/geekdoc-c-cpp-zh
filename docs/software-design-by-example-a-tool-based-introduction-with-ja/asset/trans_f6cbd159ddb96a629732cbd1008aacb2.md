

```
assert(remainder && (remainder[0] === closing),
    'Node with tag ${node.tag} not closed')
    return [node, remainder.slice(1)]
}
```

和：

```
const makeOpening = (chunk) => {
    const outer = chunk.match(TAG_AND_ATTR)
    const tag = outer[1]
    const attributes = [...outer[2].trim().matchAll(KEY_AND_VALUE)]
        .reduce((obj, [all, key, value]) => {
        obj[key] = value
        return obj
    }, {})
    let Cls = null
    if (tag == 'col') {
    Cls = DomCol
    } else if (tag == 'row') {
    Cls = DomRow
    }
    assert(Cls !== null,
    'Unrecognized tag name ${tag}')
    return new Cls(attributes)
}
```

下一步是为 CSS 规则定义一个通用类，并为每种规则类型定义子类。从最高优先级到最低优先级，我们支持的三种规则类型分别通过 ID 识别特定节点、通过 class 属性识别节点类、通过元素名识别节点类型。我们通过给类编号的简单方法来跟踪哪些规则优先于哪些规则：

```
export class CssRule {
    constructor (order, selector, styles) {
    this.order = order
    this.selector = selector
    this.styles = styles
    }
}
```

ID 规则的查询选择器写作 #name，匹配类似 <tag id="name">...</tag> 的 HTML（其中 tag 为 row 或 col）：

```
export class IdRule extends CssRule {
    constructor(selector, styles) {
    assert(selector.startsWith('#') && (selector.length > 1),
        `ID rule ${selector} must start with # and have a selector`)
    super(IdRule.ORDER, selector.slice(1), styles)
    }
    match (node) {
    return ('attributes' in node) &&
        ('id' in node.attributes) &&
        (node.attributes.id === this.selector)
    }
}
IdRule.ORDER = 0
```

类规则的查询选择器写作 .kind，匹配类似 <tag class="kind">...</tag> 的 HTML。与真正的 CSS 不同，我们每个节点只允许一个类：

```
export class ClassRule extends CssRule {
    constructor(selector, styles) {
        assert(selector.startsWith('.') && (selector.length > 1),
        `Class rule ${selector} must start with . and have a selector`)
        super(ClassRule.ORDER, selector.slice(1), styles)
    }
    match (node) {
        return ('attributes' in node) &&
        (node.attributes.class === this.selector)
    }
}
ClassRule.ORDER = 1
```

最后，标签规则仅包含其适用的节点类型名称，不带任何标点符号：

```
export class TagRule extends CssRule {
    constructor(selector, styles) {
        super(TagRule.ORDER, selector, styles)
    }
    match (node) {
        return this.selector === node.tag
    }
}
TagRule.ORDER = 2
```

我们本可以构建另一个解析器来读取 CSS 的子集并将其转换为对象，但本章已经足够长，因此我们将以 JSON 形式编写规则：

```
{
    'row': { width: 20 },
    '.kind': { width: 5 },
    '#name': { height: 10 }
}
```

并构建一个将此表示形式转换为对象集合的类：

```
export class CssRuleSet {
    constructor(json, mergeDefaults = true) {
        this.rules = this.jsonToRules(json)
    }
    jsonToRules (json) {
        return Object.keys(json).map(selector => {
            assert(typeof selector === 'string' && (selector.length > 0),
            'Require non-empty string as selector')
            if (selector.startsWith('#')) {
                return new IdRule(selector, json[selector])
            }
            if (selector.startsWith('.')) {
                return new ClassRule(selector, json[selector])
            }
            return new TagRule(selector, json[selector])
        })
    }
    findRules (node) {
        const matches = this.rules.filter(rule => rule.match(node))
        const sorted = matches.sort((left, right) => left.order - right.order)
        return sorted
    }
}
```

我们的 CSS 规则集类还有一个方法，用于查找给定 DOM 节点的规则。该方法依赖于我们为类定义的优先级值，以便对其进行排序，从而找到最具体的规则。

以下是我们的最终测试集：

```
it('styles a tree of nodes with multiple rules', async () => {
  const html = [
    '<col id="name">',
    '<row class="kind"first\nsecond</col>',
    '<row class="fourth</col>',
    '</col>'
  ]

  const dom = parseHTML(html.join(''))
  const rules = new CssRuleSet({
    'kind': { height: 3 },
    '#name': { height: 5 },
    row: { width: 10 }
  })

  dom.findRules(rules)
  assert.deepStrictEqual(dom.rules, [
    new IdRule('#name', { height: 5 })
  ])
  assert.deepStrictEqual(dom.children[0].rules, [
    new ClassRule('.kind', { height: 3 }),
    new TagRule('row', { width: 10 })
  ])
  assert.deepStrictEqual(dom.children[1].rules, [
    new TagRule('row', { width: 10 })
  ])
})
```

如果我们继续开发，将重写单元格的 getWidth 和 getHeight 方法以关注样式。我们还需要决定如何处理未定义任何样式的单元格：使用默认值、将其标记为错误，或根据子节点的内容做出选择。我们将在练习中探讨这些可能性。

> **这一切的起点**
>
> 本章的主题是这本书成长的种子之一（另一个是第 20 章讨论的调试器）。与 CSS 斗争了几年之后，我开始思考它是否真的必须如此复杂。这个问题引出了其他问题，最终导致了这一切。寓意是，要小心你所祈求的。

## 11.6 练习

### 重构节点类

重构用于表示块、行和列的类，使其：

- 1. 它们都派生自一个共同的父类。
- 2. 所有共同行为都在该父类中定义（即使只是占位符方法）。

### 处理规则冲突

修改规则查找机制，以便如果定义了两个冲突规则，则后定义的规则优先。例如，如果 row.bold 有两个定义，则 CSS 的 JSON 表示中最后出现的那个获胜。

### 处理任意标签

修改现有代码以处理任意 HTML 元素。

- 1. 解析器应识别 <anyTag>...</anyTag>。
- 2. 不再为行和列分别定义类，而应只有一个 Node 类，其 tag 属性标识其类型。

### 回收节点

修改包装代码，以便仅在需要时才创建新行和新列。例如，如果宽度为 10 的行包含字符串“fits”的文本节点，则不会插入新行和新列。

### 渲染空白背景

修改渲染代码，以便仅显示块节点中的文本，即行和列中的空白区域渲染为空格。

### 文本裁剪

- 1. 修改包装和渲染代码，以便如果文本块过宽而可用空间不足，则多余字符被裁剪。例如，如果宽度为 5 的列包含一行“unfittable”，则仅显示“unfit”。
- 2. 扩展你的解决方案，根据需要在空格处换行，以避免裁剪。

### 双向渲染

修改现有软件，以便根据请求执行从左到右或从右到左的渲染。

### 等尺寸

修改现有代码以支持弹性列，即行中的所有列自动调整为相同宽度。如果列数不能被行宽整除，则尽可能从左到右均匀分配额外空间。

### 填充元素

修改现有代码，使其：

- 1. 作者可以为行和列元素定义 padding 属性。
- 2. 渲染节点时，在内容的四周各添加相应数量的空格。

例如，HTML <row>text</row> 将渲染为：

```
+-----+
|     |
| text|
|     |
+-----+
```

其中线条显示渲染的外边框。

### 绘制边框

修改现有代码，以便元素可以指定 border: true 或 border: false（后者为默认值）。如果元素的 border 属性为 true，则使用虚线边框绘制。例如，如果 row 的 border 属性为 true，则 <row>text</row> 将渲染为：

```
+-----+
| text|
|     |
+-----+
```

- 2. 扩展你的解决方案，以便如果两个相邻单元格都有边框，则只绘制一个边框。例如，如果 col 的 border 属性为 true，则：

```
<row><col>left</col><col>right</col></row>
```

将渲染为：

```
+-----+-----+
|left |right|
+-----+-----+
```
