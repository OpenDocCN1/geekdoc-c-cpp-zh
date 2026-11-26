
looking at something like the virtual machine we will build in Chapter 19, which has a more complex method definition table:

| method | Base | Interactive | Test | Exit |
| :--- | :--- | :--- | :--- | :--- |
| clear | . | X | . | . |
| constructor | X | X | X | . |
| exit | . | X | . | X |
| getCommand | . | X | . | . |
| handle | . | X | . | . |
| help | . | X | . | . |
| input | . | X | X | . |
| interact | . | X | . | . |
| list | . | X | . | . |
| message | X | . | X | . |
| next | . | X | . | . |
| print | . | X | . | . |
| run | . | X | . | . |
| setTester | . | . | X | . |
| setVM | X | . | . | . |
| stop | . | X | . | . |
| variables | . | X | . | . |

## 14.7 Exercises

### Function length

Derive a class from Walker that reports the length in lines of each function defined in the code being checked.

### Expression depth

Derive a class from Walker that reports how deep each top-level expression in the source code is. For example, the depth of 1 + 2 * 3 is 2, while the depth of max(1 + 2 + 3) is 3 (one level for the function call, one for the first addition, and one for the nested addition).

### Downward and upward

Modify Walker so that users can specify one action to take at a node on the way down the tree and a separate action to take on the way up. (Hint: require users to specify Nodename_downward and/or Nodename_upward methods in their class, then use string concatenation to construct method names while traversing the tree.)

### Aggregating across files

Create a command-line program called sniff.js that checks for style violations in any number of source files. The first command-line argument to sniff.js must be a JavaScript source file that exports a class derived from Walker called Check that implements the checks the user wants. The other command-line arguments must be the names of JavaScript source files to be checked:

```
node sniff.js my-check.js source-1.js source-2.js
```

### Finding assertions

Write a program find-assertions.js that finds all calls to assert or assert.something and prints the assertion message (if any).

### Finding a missing parameter

- 1. Why doesn't the parameter x show up as a rule violation in the example where we check name lengths?
- 2. Modify the example so that it does.

### Finding nested indexes

Write a tool that finds places where nested indexing is used, i.e., where the program contains expressions like arr[table[i]].

### Dynamic lookup

- 1. Write a function dynamicExecution that takes an object, the name of a method, and zero or more parameters as arguments and calls that method on that object:

```
dynamicExecution(obj, 'meth', 1, 'a')
// same as obj.meth(1, 'a')
```

- 2. What doesn't this work for?

### Generators and arrays

- 1. Write a generator that takes a two-dimensional table represented as an array of arrays and returns the values in column-major order.
- 2. Write another generator that takes a similar table and returns the values in row-major order.

### Generators and identifiers

Rewrite the tool to check identifier lengths using a generator.

![](img/ef0b32257c91306664f4afb70f15ec6f_216_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

Terms defined: byte code, code coverage (in testing), compiler, Decorator pattern, macro, nested function, two hard problems in computer science

We've been writing tests since Chapter 4, but how much of our code do they actually check? One way to find out is to use a code coverage tool like Istanbul¹ that watches a program while it executes and keeps track of which lines have run and which hasn't. Making sure that each line is tested at least once doesn't guarantee that the code is bug-free, but any code that isn't run shouldn't be trusted.

Our code coverage tool will keep track of which functions have and haven't been called. Rather than rewriting Node² to keep track of this for us, we will modify the functions themselves by parsing the code with Acorn³, inserting the instructions we need into the AST, and then turning the AST back into code.

> **Simple usually isn't**
> 
> At first glance it would be a lot simpler to use regular expressions to find every line that looks like the start of a function definition and insert a line right after each one to record the information we want. Of course, some people split function headers across several lines if they have lots of parameters, and there might be things that look like function definitions embedded in comments or strings. It doesn't take long before our simple solution turns into a poorly-implemented parser for a subset of JavaScript that no-one else understands. Using a full-blown parser and working with the AST is almost always less work.

## 15.1 How can we replace a function with another function?

The first thing we need is a way to wrap up an arbitrary function call. If we declare a function in JavaScript with a parameter like ...args, all of the "extra" arguments in the call that don't line up with regular parameters are stuffed into the variable args (Figure 15.1). We can also call a function by putting values in a variable and using func(...var) to spread those values out. There's nothing special about the names args and vars: what matters is the ellipsis ...

We can use ...args to capture all of the arguments to a function call and forward them to another function. Let's start by creating functions with a varying number of parameters that run to completion or throw an exception, then run them to make sure they do what we want:

![](img/ef0b32257c91306664f4afb70f15ec6f_218_0.png)

### Figure 15.1: Using ...args to capture and spread parameters.

```
let zero = () => console.log('zero')
let one = (first) => console.log(`one(${first})`)
let two = (first, second) => console.log(`two(${first}, ${second})`)

let error = () => {
  console.log('error')
  throw new Error('from error')
  console.log('should not reach this')
}

const runAll = (title) => {
  console.log(title)
  zero()
  one(1)
  two(1, 2)
  try {
    error()
  } catch (error) {
    console.log(`caught ${error} as expected`)
  }
}

runAll('first time')
```

We can now write a function that takes a function as an input and creates a new function that handles all of the errors in the original function:

```
const replace = (func) => {
  return (...args) => {
    console.log('before')
    try {
      const result = func(...args)
      console.log('after')
      return result
    } catch (error) {
      console.log('error')
      throw error
    }
  }
}

zero = replace(zero)
one = replace(one)
two = replace(two)
error = replace(error)

runAll('second time')
```

Let's try it out:

```
first time
zero
one(1)
two(1, 2)
error
caught Error: from error as expected

second time
before
zero
after
before
one(1)
after
before
two(1, 2)
after
before
error
caught Error: from error as expected
```

This is an example of the **Decorator** design pattern. A decorator is a function whose job is to modify the behavior of other functions in some general ways. Decorators are built in to some languages (like Python*), and we can add them in most others as we have done here.

## 15.2 How can we generate JavaScript?

We could use a decorator to replace every function in our program with one that keeps track of whether or not it was called, but it would be tedious to apply the decorator to every one of our functions by hand. What we really want is a way to do this automatically for everything, and for that we need to parse and generate code.

**Other ways to do it**

A third way to achieve what we want is to let the system turn code into runnable instructions and then modify those instructions. This approach is often used in compiled languages like Java^5, where the byte code produced by the compiler is saved in files in order to be run. We can't do this here because Node compiles and runs code in a single step.

Our tool will parse the JavaScript with Acorn to create an AST, modify the AST, and then use a library called Escodegen^6 to turn the AST back into JavaScript. To start, let's look at the AST for a simple function definition, which is 73 lines of pretty-printed JSON.

```
import acorn from 'acorn'
```
