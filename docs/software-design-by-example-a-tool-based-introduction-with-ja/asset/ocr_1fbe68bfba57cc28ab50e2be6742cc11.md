![](bbox=[0.15, 0.06, 0.85, 0.4])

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
  const expr = '${name}' + 1
  console.log(name, '+ 1 =', eval(expr))
}
```