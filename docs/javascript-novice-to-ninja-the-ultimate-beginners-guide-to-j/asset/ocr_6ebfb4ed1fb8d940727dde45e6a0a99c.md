in JavaScript. This means that any valid JavaScript code can be run inside the test function.

To run this test, simply navigate to the folder that contains the file squareRoot.test.js and enter the following command:

```
```
jest -c {}
```
```

This will run all files that end in “test.js” within that folder. The -c {} flag at the end is shorthand for “configuration”. We don’t need any extra configuration, so we simply pass it as an empty object.

If everything is working okay, it should produce the following output:

```
```
<< PASS ./squareRoot.test.js
√ square root of 4 is 2 (2ms)

Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
Time:        2.996s
```
```

Hooray! This tells us that there was 1 test and it passed in a mere 2ms!

# ## Crunching Some Numbers

To demonstrate the TDD process, we’ll have a go at creating a small library called “Number Cruncher” that will contain some functions that operate on numbers. The first function we’ll try to implement will be called factorsOf(). This will take a number as a parameter and return all the factors12 of that number as an array.

12. The factors, or divisors, of a number are any integers that divide exactly into the number without leaving a remainder. For example, the factors of 6 are 1, 2, 3 and 6.