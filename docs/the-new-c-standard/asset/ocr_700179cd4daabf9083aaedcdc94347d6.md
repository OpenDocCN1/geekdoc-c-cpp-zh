The following examples are pure extensions. Where might the coding guideline comments be placed?

```
```c
 1
 2  /* This function contains assembler.
 3  */
 4  void f(void)
 5  /* This function contains assembler.
 6  */
 7  {
 8
 9  /* This function contains assembler.
10  */
11  asm("make the coffee"); /* How do we know this is an extension? */
12  } /* At least we can agree this is the end of the function. */
13
14  void no_special_comment(void)
15  {
16  asm("open the biscuits");
17  }
18
19
20  void what_syntax_error(void)
21  {
22  asm wash up, afterwards
23  }
24
25  void not_isolated(void)
26  {
27  /*
28  Enough standard C code to mean the following is not isolated.
29  */
30  asm wait for, lunch
31  }
32
```
```

Footnote

2) A strictly conforming program can use conditional features (such as those in annex F) provided the use is guarded by a #ifdef directive with the appropriate macro.

# Commentary

The definition of a macro, or lack of one, can be used to indicate the availability of certain functionality. The #ifdef directive providing a natural, language, based mechanism for checking whether an implementation supports a particular optional construct. The POSIX standard[667] calls macros, used to check for the availability (i.e., an implementations’ support) of an optional construct, feature test macros.

feature test macro

# C90

The C90 Standard did not contain any conditional constructs.

# C++

The C++ Standard also contains optional constructs. However, testing for the availability of any optional constructs involves checking the values of certain class members. For instance, an implementation’s support for the IEC 60559 Standard is indicated by the value of the member is_iec559 (18.2.1.2).

IEC 60559

# Other Languages

There is a philosophy of language standardization that says there should only be one language defined by a standard (i.e., no optional constructs). The Pascal and C90 Standard committees took this approach. Other language committees explicitly specify a multilevel standard; for instance, Cobol and SQL both define three levels of conformance.