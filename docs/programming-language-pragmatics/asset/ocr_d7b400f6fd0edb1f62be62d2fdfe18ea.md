```
[-b + sqrt(x * b - 4 * x * a c)) / (2 * a)
```

+   **6.5** Do you need a special symbol for unary negation?
+   
+   In Lisp, most of the arithmetic operators are defined to take two or more arguments, rather than strictly two. Thus `( * 2 3 4 5 )` evaluates to 120, and `( - 16 9 4 )` evaluates to 3. Show that parentheses are necessary to disambiguate arithmetic expressions in Lisp (in other words, give an example of an expression whose meaning is unclear when parentheses are removed).
+   
+   In Section 6.1.1 we claimed that issues of precedence and associativity do not arise with prefix or postfix notation. Reword this claim to make explicit the hidden assumption.

+   **6.6** Example 6.33 claims that "For certain values of x, `( 0. 1 + x ) * 10.0` and `1.0 + ( x * 10.0 )` can differ by as much as 25%, even when 0.1 and x are of the same magnitude." Verify this claim. (Warning: If you're using an x86 processor, be aware that floating-point calculations [even on single-precision variables] are performed internally with 80 bits of precision. Roundoff errors will occur only when intermediate results are stored out to memory [with limited precision] and read back in again.)

+   **6.7** Is `k(ki)` ever valid in C? Explain.

+   **6.8** Languages that employ a reference model of variables also tend to employ automatic garbage collection. Is this more than a coincidence? Explain.

+   **6.9** In Section 6.1.2 ("Orthogonality"), we noted that C uses `=` for assignment and `==` for equality testing. The language designers state: "Since assignment is about twice as frequent as equality testing in typical C programs, it's appropriate that the operator be half as long" [KR88, p. 17]. What do you think of this rationale?

+   **6.10** Consider a language implementation in which we wish to catch every use of an uninitialized variable. In Section 6.1.3 we noted that for types in which every possible bit pattern represents a valid value, extra space must be used to hold an initialized/uninitialized flag. Dynamic checks in such a system can be expensive, largely because of the address calculations needed to access the flags. We can reduce the cost in the common case by having the compiler generate code to automatically initialize every variable with a distinguished `sentinel` value. If at some point we find that a variable's value is different from the sentinel, then that variable must have been initialized. If its value is the sentinel, we must double-check the flag. Describe a plausible allocation strategy for initialization flags, and show the assembly language sequences that would be required for dynamic checks, with and without the use of sentinels.

+   **6.11** Write an attribute grammar, based on the following context-free grammar, that accumulates jump code for Boolean expressions (with short-circuiting)