# 4.9 EXP40-C. Do not modify constant objects

The C Standard, 6.7.3, paragraph 6 [ISO/IEC 9899:2011], states

> If an attempt is made to modify an object defined with a `const`-qualified type through use of an lvalue with non-`const`-qualified type, the behavior is undefined.

See also undefined behavior 64.

There are existing compiler implementations that allow `const`-qualified objects to be modified without generating a warning message.

Avoid casting away `const` qualification because doing so makes it possible to modify `const`-qualified objects without issuing diagnostics. (See EXP05-C. Do not cast away a const qualification and STR30-C. Do not attempt to modify string literals for more details.)

# 4.9.1 Noncompliant Code Example

This noncompliant code example allows a constant object to be modified:

```
const int **ipp;
int *ip;
const int i = 42;

void func(void) {
    ipp = &ip; /* Constraint violation */
    *ipp = i; /* Valid */
    *ip = 0; /* Modifies constant i (was 42) */
}
```

The first assignment is unsafe because it allows the code that follows it to attempt to change the value of the `const` object `i`.

# 4.9.1.1 Implementation Details

If `ipp`, `ip`, and `i` are declared as automatic variables, this example compiles without warning with Microsoft Visual Studio 2013 when compiled in C mode (`/tc`) and the resulting program changes the value of `i`. GCC 4.8.1 generates a warning but compiles, and the resulting program changes the value of `i`.

If `ipp`, `ip`, and `i` are declared with static storage duration, this program compiles without warning and terminates abnormally with Microsoft Visual Studio 2013, and compiles with warning and terminates abnormally with GCC 4.8.1.