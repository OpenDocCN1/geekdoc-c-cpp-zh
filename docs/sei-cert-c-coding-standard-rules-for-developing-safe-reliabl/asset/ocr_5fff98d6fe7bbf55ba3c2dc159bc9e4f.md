# 2 Preprocessor (PRE)

# 2.1 PRE30-C. Do not create a universal character name through concatenation

The C Standard supports universal character names that may be used in identifiers, character constants, and string literals to designate characters that are not in the basic character set. The universal character name \unnnnnn designates the character whose 8-digit short identifier (as specified by ISO/IEC 10646) is nnnnnnnn. Similarly, the universal character name \unnnn designates the character whose 4-digit short identifier is nnnn (and whose 8-digit short identifier is 0000nnnn).

The C Standard, 5.1.1.2, paragraph 4 [ISO/IEC 9899:2011], says

> If a character sequence that matches the syntax of a universal character name is produced by token concatenation (6.10.3.3), the behavior is undefined.

See also undefined behavior 3.

In general, avoid universal character names in identifiers unless absolutely necessary.

# 2.1.1 Noncompliant Code Example

This code example is noncompliant because it produces a universal character name by token concatenation:

```
#define assign(ucl, uc2, val) ucl##uc2 = val

void func(void) {
 int \u0041;
 /* ... */
 assign(\u04, 01, 4);
 /* ... */
}
```

# 2.1.1.1 Implementation Details

This code compiles and runs with Microsoft Visual Studio 2013, assigning 4 to the variable as expected.

GCC 4.8.1 on Linux refuses to compile this code; it emits a diagnostic reading, “stray ‘\’ in program,” referring to the universal character fragment in the invocation of the assign macro.