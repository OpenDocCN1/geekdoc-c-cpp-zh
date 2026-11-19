If we take lines 9 and 16 out from comments, this is the execution result:

```
[[[[[[[[[ Running 2 tests from 1 test suite.
[----------] Global test environment set-up.
[----------] 2 tests from SquareTest
[ RUN      ] SquareTest.PositiveNumbers
testsquare.cpp:9: Failure
Expected equality of these values:
  52
  square (6.3)
  Which is: 39.69
[  FAILED  ] SquareTest.PositiveNumbers (0 ms)
[ RUN      ] SquareTest.NegativeNumbers
testsquare.cpp:16: Failure
Expected equality of these values:
  133
  square (-9.4)
  Which is: 88.36
[  FAILED  ] SquareTest.NegativeNumbers (0 ms)
[----------] 2 tests from SquareTest (0 ms total)

[----------] Global test environment tear-down
[----------] 2 tests from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 2 tests, listed below:
[  FAILED  ] SquareTest.PositiveNumbers
[  FAILED  ] SquareTest.NegativeNumbers
```

2 FAILED TESTS

The test clearly shows that lines 9 and 16 fail. Moreover, the test shows the values: Line 9 expects 52 (first number) and receives 39.69 (second number). Line 16 expects 133 (first number) and receives 88.36 (second number).

This simple example explains several important concepts in tests: First, the program to test (the square function) and the test (testsquare.cpp) should be in two different files. This ensures that the test does not interfere with the tested function. Second, the test has expected values and the values from the function's result. To write a good test, it is necessary to know the expected result. Third, the tests can be organized into a suite.

Even though this book is about C programming, this chapter uses Google Test and it is designed for C++. Most valid C programs are also valid C++ programs. However, some valid C programs are invalid C++ programs because C++ has more reserved words than C. For example, a C program may use class as a variable name because class is not a reserved word in C. This valid C program is not a valid C++ program because class is a reserved word in C++. Similarly, new, delete, public, private, protected, operator are reserved words in C++ but not in C.

Here are some commonly used terms in the context of software tests. (1) Assertions.

In all unit testing frameworks, a key building block is assertion. Assertion checks whether something is true. The result of an assertion is success or failure. When a failure occurs, the program stops. Google Test can continue even if an assertion has failed. The previous example reported two failures. As explained in Section 3.5, you should not put assert in production code. (2) Test Suite. A test suite contains one or multiple unit tests for a