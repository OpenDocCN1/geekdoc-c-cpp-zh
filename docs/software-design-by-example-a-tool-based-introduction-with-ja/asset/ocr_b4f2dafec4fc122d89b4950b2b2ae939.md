# # Meaning

| Meaning | Selector |
|---|---|
| Element with tag "elt" | elt |
| Element with class="cls" | .cls |
| Element with id="ident" | #ident |
| child element inside a parent element | parent child |

Table 7.1: Supported patterns.

![](bbox=[0.28, 0.19, 0.7, 0.35])

Figure 7.2: Matching a simple set of query selectors.

document tree until all the selectors in the query string have matched or no matches have been import (Figure 7.2).

```
import assert from 'assert'

const select = (root, selector) => {
  const selectors = selector.split('.').filter(s => s.length > 0)
  return firstMatch(root, selectors)
}

const firstMatch = (node, selectors) => {
  assert(selectors.length > 0,
    'Require selector(s)')
}
// Not a tag.
if (node.type !== 'tag') {
  return null
}

// This node matches.
if (matchHere(node, selectors[0])) {
  // This is the last selector, so matching worked.
  if (selectors.length === 1) {
    return node
  }
}

// Try to match remaining selectors.
return firstChildMatch(node, selectors.slice(1))
}

// This node doesn't match, so try further down.
return firstChildMatch(node, selectors)

export default select
```