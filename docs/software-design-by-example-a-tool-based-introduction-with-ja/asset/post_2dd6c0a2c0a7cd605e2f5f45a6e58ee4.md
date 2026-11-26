
## Taylor & Francis
Taylor & Francis Group
http://taylorandfrancis.com

## 12 File Interpolator

Terms defined:
- header file
- literate programming
- loader
- sandbox
- search path
- shell variable

Many of the examples in these lessons are too long to show comfortably in one block of code on a printed page, so we needed a way to break them up. As an experiment, we wrote a custom module loader that reads a source file containing specially-formatted comments and then reads and inserts the files specified in those comments before running the code (Figure 12.1). Modern programming languages don't work this way, but C and C++ do this with header files, and static site generators (Chapter 9) do this to share fragments of HTML.

The special comments in our source files contain the text to put in the displayed version and file to include when loading:

```
class Something {
  /** constructor + constructor.js **/
  ...
  /** a long method + long_method.js **/
  ...
  /** another method + another_method.js **/
}
```

We got this to work, but decided to use a different approach in this book. The stumbling block was that the style-checking tool ESLint¹ didn't know what to make of our inclusions, so we would either have to modify it or build a style checker of our own. (We will actually do that in Chapter 14, but we won't go nearly as far as ESLint.)

Despite being a dead end, the inclusion tool is a good way to show how JavaScript turns source code into something it can execute. We need to be able to do this in the next couple of chapters, so we might as well tackle it now.

### 12.1 How can we evaluate JavaScript dynamically?

We want to display files as they are on the web and in print, but interpolate the files referenced in special comments when we load things with import. To do this, we need to understand the lifecycle of a JavaScript program. When we ask for a file, Node² reads the text, translates it into runnable instructions, and runs those instructions. We can do the second and third steps whenever we want using a function called eval, which takes a string as input and executes it as if it were part of the program (Figure 12.2).

![](img/ef0b32257c91306664f4afb70f15ec6f_176_0.png)

Figure 12.1: Including fragments of code to create runnable programs.

> > **This is not a good idea**
> 
> eval is a security risk: arbitrary code can do arbitrary things, so if we take a string typed in by a user and execute it without any checks it could email our bookmark list to villains all over the world, erase our hard drive, or do anything else that code can do (which is pretty much anything). Browsers do their best to run code in a sandbox for safety, but Node doesn't, so it's up to us to be (very) careful.

To see eval in action, let's evaluate an expression:

```
console.log(eval('2 + 2'))
```

```
4
```

Notice that the input to eval is not 2 + 2, but rather a string containing the digit 2, a space, a plus sign, another space, and another 2. When we call eval, it translates this string using exactly the same parser that Node uses for our program and immediately runs the result.

We can make the example a little more interesting by constructing the string dynamically:

```
const x = 1
const y = 3
const z = 5
for (const name of ['x', 'y', 'z', 'oops']) {
  const expr = `${name} + 1`
  console.log(name, '+ 1 =', eval(expr))
}
```

program in file
console.log( 'normal' )

string in memory
"console.log( 'normal' )"

normal operation

instructions in memory
CREATE temp_01 STRING 'normal'
CREATE temp_02 LOOKUP 'console' 'log'
CALL temp_02 PARAMS temp_01 END

output
normal

string in memory
"eval(console.log( 'normal' ))"

using eval

instructions in memory
CREATE temp_01 STRING 'console.log( "normal" )'
CREATE temp_02 BUILTIN 'eval'
CALL temp_02 PARAMS temp_01 END

instructions in memory
CREATE temp_01 STRING 'normal'
CREATE temp_02 LOOKUP 'console' 'log'
CALL temp_02 PARAMS temp_01 END

output
normal

Figure 12.2: eval vs. normal translation and execution.

```
x + 1 = 2
y + 1 = 4
z + 1 = 6
undefined:1
oops + 1
-
ReferenceError: oops is not defined
    at eval (eval at <anonymous> \
    (/u/stsja/file-interpolator/eval_loop.js:7:30), <anonymous>:1:1:1)
    at /u/stsja/file-interpolator/eval-loop.js:7:30
    at ModuleJob.run (internal/modules/esm/module_job.js:152:23)
    at async Loader.import (internal/modules/esm/loader.js:166:24)
    at async Object.loadESM (internal/process/esm_loader.js:88:5)
```

The first time the loop runs the string is 'x + 1'; since there's a variable called x in scope, eval does the addition and we print the result. The same thing happens for the variables y and z, but we get an error when we try to evaluate the string 'oops + 1' because there is no variable in scope called oops.

eval can use whatever variables are in scope when it's called, but what happens to any variables it defines? This example creates a variable called x and runs console.log to display it, but as the output shows, x is local to the eval call just as variables created inside a function only exist during a call to that function:

```
const code = `
const x = 'hello'
console.log('x in eval is', x)
`
eval(code)
console.log('typeof x after eval', typeof x)
```

```
x in eval is hello
typeof x after eval undefined
```

However, eval can modify variables defined outside the text being evaluated in the same way that a function can modify global variables:

```
let x = "original"
eval("x = 'modified'")
console.log('x after eval is', x)
```

```
x after eval is modified
```

This means that if the text we give to eval modifies a structure that is defined outside the text, that change outlives the call to eval:

```
const seen = {}
for (const name of ['x', 'y', 'z']) {
  const expr = `seen["${name}"] = ${name}.toUpperCase()`
  eval(expr)
}
console.log(seen)
```

```
{ x: 'X', y: 'Y', z: 'Z' }
```

The examples so far have all evaluated strings embedded in the program itself, but eval doesn't care where its input comes from. Let's move the code that does the modifying into to-be-loaded.js:

```
// Modify a global structure defined by whoever loads us.
from_loaded_file = 'from loaded file'
```

This doesn't work on its own because Seen isn't defined:

```
/usr/stjs/file-interpolator/to-be-loaded.js:3
Seen.from_loaded_file = 'from loaded file'
^
ReferenceError: Seen is not defined
at /usr/stjs/file-interpolator/to-be-loaded.js:3:1
at ModuleJob.run (internal/modules/esm/module_job.js:152:23)
at async Loader.import (internal/modules/esm/loader.js:166:24)
at async Object.loadESM (internal/process/esm_loader.js:68:5)
```

But if we read the file and eval the text after defining Seen, it does what we want:

```
import fs from 'fs'

const Seen = {}

const filename = process.argv[2]
const content = fs.readFileSync(filename, 'utf-8')
console.log('before eval, Seen is', Seen)
eval(content)
console.log('after eval, Seen is', Seen)
```

```
node does-the-loading.js to-be-loaded.js
```

```
before eval, Seen is {}
after eval, Seen is { from_loaded_file: 'from loaded file' }
```

### 12.2 How can we manage files?

The source files in this book are small enough that we don't have to worry about reading them repeatedly, but we would like to avoid re-reading things unnecessarily in large systems or when there might be network delays. The usual approach is to create a cache using the Singleton pattern that we first met in Chapter 4. Whenever we want to read a file, we check to see if it's already in the cache (Figure 12.3). If it is, we use that copy; if not, we read it and add it to the cache using the file path as a lookup key.

We can write a simple cache in just a few lines of code:

```
import fs from 'fs'

class Cache {
  constructor () {
    this.loaded = new Map()
  }

  need (name) {
    if (this.loaded.has(name)) {
      console.log(`returning cached value for ${name}`)
      return this.loaded.get(name)
    }
    console.log(`loading ${name}`)
    const content = fs.readFileSync(name, 'utf-8')
    const result = eval(content)
    this.loaded.set(name, result)
    return result
  }
}

const cache = new Cache()

export default (name) => {
  return cache.need(name)
}
```

![](img/ef0b32257c91306664f4afb70f15ec6f_180_0.png)

Figure 12.3: Using the Singleton pattern to implement a cache of loaded files.

Since we are using eval, though, we can't rely on export to make things available to the rest of the program. Instead, we rely on the fact that the result of an eval call is the value of the last expression evaluated. Since a variable name on its own evaluates to the variable's value, we can create a function and then use its name to "export" it from the evaluated file:

```
// Define.
const report = (message) => {
  console.log(`report in import-01.js with message "${message}"`)
}

// Export .
report
