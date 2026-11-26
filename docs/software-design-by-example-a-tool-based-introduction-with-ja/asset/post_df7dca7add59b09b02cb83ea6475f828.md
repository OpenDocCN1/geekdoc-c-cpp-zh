
![](img/ef0b32257c91306664f4afb70f15ec6f_55_0.png)

### Figure 4.2: Creating a singleton, recording tests, and running them.

Finally, our Hope class can report results as both a terse one-line summary and as a detailed listing. It can also provide the titles and results of individual tests so that if someone wants to format them in a different way (e.g., as HTML) they can do so:

```
terse () {
    return this.test_cases()
        .map(({title, results}) => `<${title}: ${results.length}>`)
        .join('')
}

verbose () {
    let report = ''
    let prefix = ''
    for (const [title, results] of this.test_cases()) {
        report += `${prefix}${title}:`
        prefix = '\n'
        for (const r of results) {
            report += `\t${prefix} ${r}`
        }
    }
    return report
}

cases () {
    return [
        ['passes', this.passes],
        ['fails', this.fails],
        ['errors', this.errors]
    ]
}
```

> **Who's calling?**
> 
> Hope.test uses the caller^4 module to get the name of the function that is registering a test. Reporting the test's name helps the user figure out where to start debugging; getting it via introspection rather than requiring the user to pass the function's name as a string reduces typing and guarantees that what we report is accurate. Programmers will often copy, paste, and modify tests; sooner or later (probably sooner) they will forget to modify the copy-and-pasted function name being passed into `Hope.test` and will then lose time trying to figure out why `test_this` is failing when the failure is actually in `test_that`.

## 4.4 How can we build a command-line interface for testing?

Most programmers don't enjoy writing tests, so if we want to do it, we have to make it as painless as possible. A couple of `import` statements to get `assert` and `hope` and then one function call per test is about as simple as we can make the tests themselves:

```
import assert from 'assert';
import hope from './hope.js';

hope.test('Sum of 1 and 2', () => assert((1 + 2) === 3))
```

But that just defines the tests—how will we find them so that we can run them? One option is to require people to `import` each of the files containing tests into another file:

```
// all-the-tests.js

import './test-add.js';
import './test-sub.js';
import './test-mul.js';
import './test-div.js';

Hope.run()

...
```

Here, `all-the-tests.js` imports other files so that they will register tests as a **side effect** via calls to `hope.test` and then calls `Hope.run` to execute them. It works, but sooner or later (probably sooner) someone will forget to import one of the test files.

A better strategy is to load test files **dynamically**. While `import` is usually written as a statement, it can also be used as an `async` function that takes a path as a parameter and loads the corresponding file. The program `pray.js` (shown below) does this; as before, loading files executes the code they contain, which registers tests as a side effect:

```
import minimist from 'minimist';
import glob from 'glob'
import hope from './hope.js';

const main = async (args) => {
  const options = parse(args)
  if (options.filenames.length === 0) {
    options.filenames = glob.sync('${options.root}/**/test-*.js')
  }
}
for (const f of options.filenames) {
  await import(f)
}
hope.run()
const result = (options.output === 'terse')
  ? hope.terse()
  : hope.verbose()
console.log(result)
}

main(process.argv.slice(2))
```

By default, this program finds all files below the current working directory whose names match the pattern `test-*.js` and uses terse output. Since we may want to look for files somewhere else, or request verbose output, the program needs to handle command-line arguments. The minimist module does this in a way that is consistent with Unix conventions. Given command-line arguments after the program's name (i.e., from process.argv[2] onward), it looks for patterns like -x something and creates an object with flags as keys and values associated with them.

### Filenames in minimist

If we use a command line like pray.js -v something.js, then something.js becomes the value of -v. To indicate that we want something.js added to the list of trailing filenames associated with the special key _ (a single underscore), we have to write pray.js -v -- something.js. The double dash is a common Unix convention for signalling the end of parameters.

Our test runner is now complete, so we can try it out with some files containing tests that pass, fail, and contain errors:

```
node pray.js -v
```

```
passes:
/u/stja/unit-test/test-add.js::Sum of 1 and 2
/u/stja/unit-test/test-sub.js::Difference of 1 and 2
fails:
/u/stja/unit-test/test-div.js::Quotient of 1 and 0
/u/stja/unit-test/test-mul.js::Product of 1 and 2
errors:
/u/stja/unit-test/test-missing.js::Sum of x and 0
```

### Infinity is allowed

test-div.js contains the line:

```
hope.test('Quotient of 1 and 0', () => assert((1 / 0) == 0))
```

This test counts as failure rather than an error because the result of dividing by zero is the special value Infinity rather than an arithmetic error.

Loading modules dynamically so that they can register something for us to call later is a common pattern in many programming languages. Control flow goes back and forth between the framework and the module being loaded as this happens so we must specify the lifecycle of the loaded modules quite carefully. Figure 4.3 illustrates what happens when a pair of files test-add.js and test-sub.js are loaded by our framework:

- 1. pray loads hope.js.
- 2. Loading hope.js creates a single instance of the class Hope.
- 3. pray uses glob to find files with tests.
- 4. pray loads test-add.js using import as a function.
- 5. As test-add.js runs, it loads hope.js. Since hope.js is already loaded, this does not create a new instance of Hope.

![](img/ef0b32257c91306664f4afb70f15ec6f_58_0.png)

- 6. test-add.js uses hope.test to rerun a test (which does not run yet).
- 7. pray then loads test-sub.js...
- 8. ...which loads Hope...
- 9. ...then registers a test.
- 10. pray can now ask the unique instance of Hope to run all of the tests, then get a report from the Hope singleton and display it.

## 4.5 Exercises

### Asynchronous globbing

Modify pray.js to use the asynchronous version of glob rather than glob.sync.

### Timing tests

Install the microtime package and then modify the dry-run.js example so that it records and reports the execution times for tests.

6 https://www.npmjs.com/package/microtime

### Approximately equal

1. Write a function `assertApproxEqual` that does nothing if two values are within a certain tolerance of each other but throws an exception if they are not:

```
// throws exception
assertApproxEqual(1.0, 2.0, 0.01, 'Values are too far apart')

// does not throw
assertApproxEqual(1.0, 2.0, 10.0, 'Large margin of error')
```

2. Modify the function so that a default tolerance is used if none is specified:

```
// throws exception
assertApproxEqual(1.0, 2.0, 'Values are too far apart')

// does not throw
assertApproxEqual(1.0, 2.0, 'Large margin of error', 10.0)
```

3. Modify the function again so that it checks the relative error instead of the absolute error. (The relative error is the absolute value of the difference between the actual and expected value, divided by the absolute value.)

### Rectangle overlay

A windowing application represents rectangles using objects with four values: x and y are the coordinates of the lower-left corner, while w and h are the width and height. All values are non-negative: the lower-left corner of the screen is at (0, 0) and the screen's size is WIDTHxHEIGHT.

1. Write tests to check that an object represents a valid rectangle.

2. The function `overlay(a, b)` takes two rectangles and returns either a new rectangle representing the region where they overlap or null if they do not overlap. Write tests to check that `overlay` is working correctly.

3. Do your tests assume that two rectangles that touch on an edge overlap or not? What about two rectangles that only touch at a single corner?

### Selecting tests

Modify `pray.js` so that if the user provides `-s pattern` or `--select pattern` then the program only runs tests in files that contain the string `pattern` in their name.

### Tagging tests

Modify `hope.js` so that users can optionally provide an array of strings to tag tests:

```
hope.test('Difference of 1 and 2',
 () => assert(1 - 2 === -1),
 ['math', 'fast'])
```

Then modify `pray.js` so that if users specify either `-t tagName` or `--tag tagName` only tests with that tag are run.
