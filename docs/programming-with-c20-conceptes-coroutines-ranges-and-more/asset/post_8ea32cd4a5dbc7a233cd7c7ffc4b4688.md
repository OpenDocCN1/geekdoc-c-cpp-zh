
```
4 {
5 void Consume(int v) { _amount -= v; }
6
7 int Available() const { return _amount; }
8
9 private:
10 int _amount;
11
12 };
```

## 12.6.2 Ensure compile-time Initialization

Now that constexpr helps us to fix this situation by introducing constant initialization is great, but how can we be sure? The answer is we can't. Some refactoring, removing the constexpr from the constructor, is all that is needed. This is where constinit comes into play. The job of constinit is to assert that constant initialization happens. Once applied to the variable that must be initialized at compile-time, as shown in Listing 12.26, the compiler returns an error if the condition isn't met.

```
1 Human human(5); B Create global human object
2 constinit Air air(9); A Create global air object
```

You can say that all constinit does is to check that the constructor of the object is constexpr or consteval.

## Table 12.3: Meaning of constexpr and constinit.

| Keyword | Function |
| :--- | :--- |
| constexpr | Evaluated at compile-time, const at run-time |
| constexpr const | Redundant, use only constexpr, which implies const |
| consteval | Evaluated at compile-time, const at run-time |
| consteval const | A code-smell. Use only constexpr |

Applying constinit here is exactly what’s needed. We cannot use constexpr for the variable air. This implies an implicit const, making it impossible to take a deep breath from air. You can see constexpr as constinit plus const. This gives us the ability to differentiate.

Table 12.3 on page 324 presents an overview of what constexpr and constinit mean. The table shows what to avoid as well.

> **Cliff notes**
> 
> - Never use std::is_constant_evaluated in a constexpr if.
> - Use constinit to assert constant initialization, and with that, prevent the static initialization problem.

## Acronyms

- ABI Application Binary Interface.
- ADL Argument Dependent Lookup.
- API Application Programming Interface.
- ASCII American Standard Code for Information Interchange.
- AST Abstract Syntax Tree.
- BCD Binary Coded Digit.
- CRTP Curiously Recurring Template Pattern.
- CTAD Class Template Argument Deduction.
- DesDeMovA Destructor defined Deleted Move As...
- EBO Empty Base Optimization.
- FSM finite state machine.
- GP Generic Programming.
- IDE Integrated Development Environment.
- IEEE Institute of Electrical and Electronics Engineers.
- ISBN International Standard Book Number.
- MRN Medical Record Number.
- NaN Not a Number.
- NTTP non-type template parameter.
- OOP Object Oriented Programming.
- PIMPL Pointer to implementation.
- POSIX Portable Operating System Interface.
- RVO Return value optimization.
- SFINAE substitution failure is not an error.
- STL Standard Template Library.
- TCP/IP Transmission Control Protocol / Internet Protocol.
- TMP Template Meta-Programming.
- UB Undefined Behavior.
- UDL user-defined literal.
- UI User Interface.

## Bibliography

- [1] H. Sutter, "GotW #94 Solution: AAA Style (Almost Always Auto)."[Online]. Available: https://herbsutter.com/2013/08/12/gotw-94-solution-aaa-style-almost-always-auto/
- [2] D. Knuth, The Art of Computer Programming: Volume 1: Fundamental Algorithms. Pearson Education, 1997. [Online]. Available: https://books.google.de/books?id=x9AsAwAAQBAJ
- [3] A. S. Tanenbaum, Computer networks, 5th ed. Prentice Hall PTR, 2011.
- [4] P. Sommerlad, "C++Now 2019: Peter Sommerlad "Rule of DesDeMovA"." [Online]. Available: https://www.youtube.com/watch?v=f4iIHN3_IIA
- [5] V. Zverovich, "std::format improvements," Feb 2021. [Online]. Available: http://wg21.link/p2216r3

## Index

### A

- ABI ........................ 140
- ADL ........................ 179
- aggregate ... 193, 223–227, 229, 232, 234–237, 239, 241, 242, 244, 246, 250, 252, 254, 294, 295
- API ... 70, 73, 138, 141, 158, 212, 242, 274
- ASCII ...................... 79
- AST ........................ 140

### B

- BCD ........................ 194

### C

- C++11
  - User-defined literals ...... 258
  - User-provided vs. user-declared ... 224
- C++14
  - A digit separator .......... 148
  - A sample element ........... 10
  - Generic lambdas ............ 210
  - Lambda init-capture ........ 215
  - Variable templates ......... 19
- C++17
  - constexpr if ............... 41
  - std::optional .............. 45
  - std::string_view ........... 117
  - Class Template Argument Deduction ... 241
- Class Template Argument deduction guides ... 244
- 244
- Fold expressions ........... 20
- concept .................... 18
- consteval .................. 301, 321
- constexpr .................. 301, 317
- function ................... 301, 317
- if ......................... 309
- variable ................... 301, 303, 316
- constinit .................. 301, 325
- constrained
  - auto return-type ........... 40
  - auto types ................. 38
  - auto variables ............. 38
  - destructor ................. 47
- constraint
  - ad hoc ..................... 30, 50
  - placeholder type ........... 22
  - placeholder variable ....... 40
  - type ....................... 22, 23, 41
- coroutine ... 65, 67–77, 83, 84, 86, 89, 91, 99–102, 104–106
  - async-generator ............ 85, 87, 93
  - generator .................. 70, 72, 73, 82, 88, 91, 95, 97
  - stackful ................... 69, 101
  - stackless .................. 69
- CRTP ....................... 126
- CTAD ....................... 126, 241, 244, 254, 272, 273

### D

- DesDeMovA .................. 97

### E

- designated initializers . . . 225–232, 234, 246
- EBO . . . 295, 296

### F

- fmtlib . . . 153
- fold expression . . . 20, 28, 261, 262
- FSM . . . 69, 70, 73, 95
- function template
  - variadic . . . 18

### G

- global module fragment . . . 135
- GP . . . 17, 34

### H

- header unit . . . 134–136, 143

### I

- IDE . . . 38
- IEEE . . . 252
- iostream . . . 148–155, 159, 162, 166, 174
- ISBN . . . 205, 206, 209
- iterator
  - bidirectional . . . 123
  - contiguous . . . 123
  - forward . . . 123
  - input . . . 123
  - output . . . 123
  - random_access . . . 123

### L

- lambda
  - captureless . . . 208
  - generic . . . 210, 211
  - generic variadic . . . 213

### M

- module
  - implementation . . . 135, 136
  - interface . . . 135, 136
  - named . . . 134–136, 139, 140, 143
- MRN . . . 176, 177, 186

### N

- NaN . . . 188, 251
- NTTP . . . 31, 33, 37, 94, 172, 210, 249–254, 256, 258, 265

### O

- OOP . . . 81
- out-of-line . . . 142

### P

- pack expansion . . . 20
- parameter pack . . . 20
- PIMPL . . . 140
- POSIX . . . 153, 241, 242, 270
- promise type . . . 71
- pull model . . . 118
- Purview . . . 136

### R

- range
  - adaptor . . . 118–122, 124, 126–129
  - algorithm . . . 116, 122
  - common . . . 114, 120
  - concept . . . 124
  - lazy . . . 118
  - sized . . . 115
  - view . . . 117, 124
- requires
  - clause . . . 22, 23, 26, 41, 44, 45, 47–50, 63, 64
  - expression . . . 23–29, 38, 41, 63
- RVO .................... 230, 231

### S

- s .................... 139, 140, 143
- sentinel type ............ 115
- SFINAE ................... 21, 40
- STL. 17, 29, 39, 57, 58, 62, 106, 107, 110–115, 119, 124, 126, 132, 188, 197, 220, 232, 256, 269, 277–279, 284, 286, 289

### T

- template
  - abbreviated function 34, 36, 39, 271, 308, 317
  - class .................... 56, 299
  - function ..... 34, 35, 40, 41, 56, 57, 64, 66, 244, 247, 250, 256, 260, 261, 269, 308
  - variable ................. 264
  - variadic ... 17, 88, 127, 153, 154, 170, 211, 214, 215, 258, 264, 318
  - variadic function ........ 20, 21, 76
- TMP .................... 17, 19

### U

- UB. 89, 106, 110, 111, 118, 204, 218, 269, 277, 292
- UDL .................... 257, 258, 264, 265
- UI ..................... 145
