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
  const expr = `seen["$name"] = $${name}.toUpperCase()`
  eval(expr)
}
console.log(seen)
```

```
{ x: 'X', y: 'Y', z: 'Z' }
```