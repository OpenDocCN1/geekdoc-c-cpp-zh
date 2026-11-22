# On Windows (Cygwin Terminal):

bash:

```
gcc -o check_factorial check_factorial.c factorial.c -lcheck -lm -lrt -lpthread -lsubunit
```

To run the test:

bash:

```
./check_factorial
```

If everything is working correctly, you should see output indicating that your tests passed. If a test failed, Check would let you know which test failed and what the failing condition was.

console:

```
Running suite(s): Factorial
100%: Checks: 1, Failures: 0, Errors: 0
```

This wraps up our introduction to writing and running simple unit tests using the Check framework. Remember that unit testing is a powerful tool to verify that your functions are behaving as expected and can save you a lot of debugging time in the long run.