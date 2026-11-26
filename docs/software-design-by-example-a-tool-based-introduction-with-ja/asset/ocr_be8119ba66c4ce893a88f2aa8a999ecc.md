# From require to import

Write a function that searches code for simple calls to `require` and replaces them with calls to `import`. This function only needs to work for the simplest case; for example, if the input is:

```
const name = require('module')
```

then the output is:

```
import name from 'module'
```

# Removing empty constructors

Write a function that removes empty constructors from class definitions. For example, if the input is:

```
class Example {
  constructor () {
  }

  someMethod () {
    console.log('some method')
  }
}
```

then the output should be:

```
class Example {
  someMethod () {
    console.log('some method')
  }
}
```