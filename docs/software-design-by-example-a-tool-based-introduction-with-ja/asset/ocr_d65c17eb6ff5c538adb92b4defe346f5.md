![](bbox=[0.13, 0.06, 0.85, 0.19])

Figure 17.5: Assembling fragments and modules to create a bundle.

```
const initialize = (creators) => {
// /u/stjs/stjs/module-bundler/simple/main.js
creators.set('//u/stjs/stjs/module-bundler/simple/main.js',
(module, require) => {const other = require('./other')
console.log(other)})
}

const main = () => {
console.log('main')
}

module.exports = main
})
// /u/stjs/stjs/module-bundler/simple/other.js
creators.set('//u/stjs/stjs/module-bundler/simple/other.js',
(module, require) => {const other = (caller) => {
return `other called from ${caller}`.
}
module.exports = other
})
}
```

and then load the result and call initialize:

```
Map(2) {
'//u/stjs/module-bundler/simple/main.js' => [Function (anonymous)],
'//u/stjs/module-bundler/simple/other.js' => [Function (anonymous)]
}
```

# 17.4 How can files access each other?

The code we have built so far has not created our exports; instead, it has built a lookup table of functions that can create what we asked for. More specifically we have:

+   - a lookup table from absolute filenames to functions that create module exports;
+   - a lookup table from the importer's absolute filename to pairs storing the name of the required file as it was written and the required file's absolute filename; and