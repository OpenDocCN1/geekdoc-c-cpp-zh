```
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
```

To test this code, we start with the last of these three short files:

```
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
```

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
```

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
```