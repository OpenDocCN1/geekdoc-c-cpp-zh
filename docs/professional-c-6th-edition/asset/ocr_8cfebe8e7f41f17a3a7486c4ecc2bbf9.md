```
int getA() const { return m_a; }
int getB() const { return m_b; }

private:
int m_a { 0 };
int m_b { 0 };
};
```

Exercise 30-3: If you are using Visual C++, implement the unit tests that you've listed in Exercise 30-2 using the Visual C++ Testing Framework.

Exercise 30-4: Suppose you have written a function to calculate the factorial of a number. The factorial of a number n, written as n!, is the product of all numbers 1 to n. For example, 3! equals 1x2x3. You decide to follow the advice given in this chapter and to write unit tests for your code. You run the code to calculate 10!; it produces 3628800. You write a unit test that verifies that the code produces 3628800 when asked to calculate the factorial of 10. What do you think of such a unit test?