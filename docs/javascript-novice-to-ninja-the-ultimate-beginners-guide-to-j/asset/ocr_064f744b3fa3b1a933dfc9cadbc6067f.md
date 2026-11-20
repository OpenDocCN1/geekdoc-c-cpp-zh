```
at Object.<anonymous>.test
✓ (numberCruncher.test.js:22:10)
↳ at process._tickCallback
↳ (internal/process/next_tick.js:103:7)

✓ factors of 12 (4ms)
✕ 2 is prime (1ms)
✕ 10 is not prime (1ms)

Test Suites: 1 failed, 1 total
Tests: 2 failed, 1 passed, 3 total
Snapshots: 0 total
Time: 0.812s, estimated 1s
Ran all test suites.
```

This is to be expected, since we're yet to write any code for them.

We'd better write the isPrime() function. This will use the factorsOf() function and check to see if the number of factors in the array returned by the factorsOf() function is 2. This is because all prime numbers have precisely two factors. Add the following code to the bottom of the numberCruncher.test.js file:

```
function isPrime(n) {
  return factorsOf(n).length === 2;
}
```

Now if we run the tests again, we can see that all three of our tests have passed:

```
jest -c {}
<< PASS ./numberCruncher.test.js
✓ factors of 12 (6ms)
✓ 2 is prime (1ms)
✓ 10 is not prime (1ms)
```