```
} }
const initialize = (creators) => {
  // /u/stjs/stjs/module-bundler/simple/main.js
  creators.set('/u/stjs/stjs/module-bundler/simple/main.js',
    module, require =
    makeRequire('/u/stjs/stjs/module-bundler/simple/main.js') =>
    (const other = require('./other'))
  )
  const main = () => {
    console.log(other('main'))
  }
  module.exports = main
}
// /u/stjs/stjs/module-bundler/simple/other.js
creators.set('/u/stjs/stjs/module-bundler/simple/other.js',
  module, require =
  makeRequire('/u/stjs/stjs/module-bundler/simple/other.js') =>
  (const other = (caller) => {
    return `other called from ${caller}`
  })
)
module.exports = other
}
}
initialize(creators)

const start = creators.get('/u/stjs/stjs/module-bundler/simple/main.js')
const m = {
  start(m) {
    m.exports()
  }
}
m.exports()
```

```
other called from main
```

and so does our most complicated test with main and four other files:

```
topLeft from main
topRight from main with topLeft from topRight and bottomRight from \
topRight
bottomLeft from main with topLeft from bottomLeft and bottomRight from \
bottomLeft
bottomRight from main
```