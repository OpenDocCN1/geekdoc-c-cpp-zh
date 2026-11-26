```
import transitiveClosure from './transitive-closure.js'

const result = transitiveClosure(process.argv[2])
console.log(JSON.stringify(result, null, 2))
```

```
node test-transitive-closure.js full/main.js
```

```
{
  "./stjs/module-bundler/full/main.js": {
    "./top-left": "./stjs/module-bundler/full/top-left.js",
    "./top-right": "./stjs/module-bundler/full/top-right.js",
    "./subdir/bottom-left": \\
      "./stjs/module-bundler/full/subdir/bottom-left.js",
    "./subdir/bottom-right": \\
      "./stjs/module-bundler/full/subdir/bottom-right.js"
  },
  "./stjs/module-bundler/full/subdir/bottom-right.js": {
    "./stjs/module-bundler/full/subdir/bottom-left.js": {},
    "./top-left": "./stjs/module-bundler/full/top-left.js",
    "./bottom-left": \\
      "./stjs/module-bundler/full/subdir/bottom-right.js"
  },
  "./stjs/module-bundler/full/top-left.js": {},
  "./stjs/module-bundler/full/top-right.js": {
    "./top-left": "./stjs/module-bundler/full/top-left.js",
    "./subdir/bottom-right": \\
      "./stjs/module-bundler/full/subdir/bottom-right.js"
  }
}
```

The real cost, though, is the extra complexity of the data structure: it took a couple of tries to get it right, and it will be harder for the next person to understand than the original. Comprehension and maintenance would be a little easier if we could draw diagrams directly in our source code, but as long as we insist that our programs be stored in a punchcard-compatible format (i.e., as lines of text), that will remain a dream.

# 17.3 How can we safely combine several files into one?

We now need to combine the files we have found into one while keeping each one in its own namespace. We do this using the same method we used in Chapter 13: wrap the source code in an IIFE, giving that IIFE a module object to fill in and an implementation of `require` to resolve dependencies *within the bundle*. For example, suppose we have this file:

```
const main = () => {
  console.log('in main')
}

module.exports = main
```

The wrapped version will look like this:

```
const wrapper = (module, require) => {
  const main = () => {
    console.log('in main')
```