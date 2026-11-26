
```
assert(remainder && (remainder[0] === closing),
    'Node with tag ${node.tag} not closed')
    return [node, remainder.slice(1)]
}
```

and:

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

The next step is to define a generic class for CSS rules with a subclass for each type of rule. From highest precedence to lowest, the three types of rules we support identify specific nodes via their ID, classes of nodes via their class attribute, and types of nodes via their element name. We keep track of which rules take precedence over which through the simple expedient of numbering the classes:

```
export class CssRule {
    constructor (order, selector, styles) {
    this.order = order
    this.selector = selector
    this.styles = styles
    }
}
```

An ID rule's query selector is written as #name and matches HTML like <tag id="name">...</tag> (where tag is row or col):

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

A class rule's query selector is written as .kind and matches HTML like <tag class="kind">...</tag>. Unlike real CSS, we only allow one class per node:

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

Finally, tag rules just have the name of the type of node they apply to without any punctuation:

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

We could build yet another parser to read a subset of CSS and convert it to objects, but this chapter is long enough, so we will write our rules as JSON:

```
{
    'row': { width: 20 },
    '.kind': { width: 5 },
    '#name': { height: 10 }
}
```

and build a class that converts this representation to a set of objects:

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

Our CSS ruleset class also has a method for finding the rules for a given DOM node. This method relies on the precedence values we defined for our classes in order to sort them so that we can find the most specific.

Here's our final set of tests:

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

If we were going on, we would override the cells' getWidth and getHeight methods to pay attention to styles. We would also decide what to do with cells that don't have any styles defined: use a default, flag it as an error, or make a choice based on the contents of the child nodes. We will explore these possibilities in the exercises.

> **Where it all started**
>
> This chapter's topic was one of the seeds from which this entire book grew (the other being debuggers discussed in Chapter 20). After struggling with CSS for several years, I began wondering whether it really had to be so complicated. That question led to others, which eventually led to all of this. The moral is, be careful what you ask.

## 11.6 Exercises

### Refactoring the node classes

Refactor the classes used to represent blocks, rows, and columns so that:

- 1. They all derive from a common parent.
- 2. All common behavior is defined in that parent (if only with placeholder methods).

### Handling rule conflicts

Modify the rule lookup mechanism so that if two conflicting rules are defined, the one that is defined second takes precedence. For example, if there are two definitions for row.bold, whichever comes last in the JSON representation of the CSS wins.

### Handling arbitrary tags

Modify the existing code to handle arbitrary HTML elements.

- 1. The parser should recognize <anyTag>...</anyTag>.
- 2. Instead of separate classes for rows and columns, there should be one class Node whose tag attribute identifies its type.

### Recycling nodes

Modify the wrapping code so that new rows and columns are only created if needed. For example, if a row of width 10 contains a text node with the string “fits”, a new row and column are not inserted.

### Rendering a clear background

Modify the rendering code so that only the text in block nodes is shown, i.e., so that the empty space in rows and columns is rendered as spaces.

### Clipping text

- 1. Modify the wrapping and rendering so that if a block of text is too wide for the available space the extra characters are clipped. For example, if a column of width 5 contains a line “unfittable”, only “unfit” appears.
- 2. Extend your solution to break lines on spaces as needed in order to avoid clipping.

### Bidirectional rendering

Modify the existing software to do either left-to-right or right-to-left rendering upon request.

### Equal sizing

Modify the existing code to support elastic columns, i.e., so that all of the columns in a row are automatically sized to have the same width. If the number of columns does not divide evenly into the width of the row, allocate the extra space as equally as possible from left to right.

### Padding elements

Modify the existing code so that:

- 1. Authors can define a padding attribute for row and column elements.
- 2. When the node is rendered, that many blank spaces are added on all four sides of the contents.

For example, the HTML <row>text</row> would render as:

```
+-----+
|     |
| text|
|     |
+-----+
```

where the lines show the outer border of the rendering.

### Drawing borders

Modify the existing code so that elements may specify border: true or border: false (with the latter being the default). If an element's border property is true, it is drawn with a dashed border. For example, if the border property of row is true, then <row>text</row> is rendered as:

```
+-----+
| text|
|     |
+-----+
```

- 2. Extend your solution so that if two adjacent cells both have borders, only a single border is drawn. For example, if the border property of col is true, then:

```
<row><col>left</col><col>right</col></row>
```

is rendered as:

```
+-----+-----+
|left |right|
+-----+-----+
```
