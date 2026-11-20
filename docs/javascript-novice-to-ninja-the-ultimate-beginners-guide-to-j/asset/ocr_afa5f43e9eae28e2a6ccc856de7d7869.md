```
at factorsOf (numberCruncher.test.js:8:11)
at isPrime (numberCruncher.test.js:23:10)
at Object.<anonymous>.<test>
↵ (numberCruncher.test.js:65:10)

✓ Returns factors of 12 (4ms)
✓ 2 is prime (1ms)
✓ 10 is not prime
✓ Exception for non-numerical data
✓ Exception for negative numbers (1ms)
✓ Exception for non-integer numbers
✗ Non-numerical data returns not prime (2ms)
✗ Non-integer numbers return not prime
✗ Negative numbers return not prime (1ms)

Test Suites: 1 failed, 1 total
Tests: 3 failed, 6 passed, 9 total
Snapshots: 0 total
Time: 3.516s
Ran all test suites.
```

Oh, no! Our tests for the `factorsOf()` function all pass... but the exceptions have caused the `isPrime()` function to choke and fail the tests. We need to add code that handles any exceptions that might be thrown when the `factorsOf()` function is called from within the `isPrime()` function. This sounds like a job for a try and catch block! Change the `isPrime()` function in the `numberCruncher.test.js` file to the following:

```
function isPrime(n) {
try {
return factorsOf(n).length === 2;
} catch(error) {
return false;
}
}
```