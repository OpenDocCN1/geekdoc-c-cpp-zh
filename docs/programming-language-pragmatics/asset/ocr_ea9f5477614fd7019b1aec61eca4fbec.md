```
```ada
declare
   type month is (jan, feb, mar, apr, may, jun,
                  jul, aug, sep, oct, nov, dec);
   type print_base is (dec, bin, oct, hex);
   mo : month;
   pb : print_base;
begin
   mo := dec;    -- the month dec (since mo has type month)
   pb := oct;    -- the print-base oct (since pb has type print_base)
   print(oct);   -- error! insufficient context
                 -- to decide which oct is intended
```
```

# Figure 3.11 Overloading of enumeration constants in Ada.

The initial assignment to a will, on most machines, require that *p be loaded into a register. Since accessing memory is expensive, the compiler will want to hang on to the loaded value and reuse it in the assignment to b. It will be unable to do so, however, unless it can verify that p and q cannot refer to the same object—that is, that *p and *q are not aliases. While compile-time verification of this sort is possible in many common cases, in general it’s undecidable.

# 3.5.2 Overloading

Most programming languages provide at least a limited form of overloading. In C, for example, the plus sign (+) is used to name several different functions, including signed and unsigned integer and floating-point addition. Most programmers don’t worry about the distinction between these two functions—both are based on the same mathematical concept, after all—but they take arguments of different types and perform very different operations on the underlying bits.

# EXAMPLE 3.22 Overloaded enumeration constants in Ada

A more sophisticated form of overloading appears in the enumeration constants of Ada. In Figure 3.11, the constants oct and dec refer either to months or numeric bases, depending on the context in which they appear.

Within the symbol table of a compiler, overloading must be handled (resolved) by arranging for the lookup routine to return a list of possible meanings for the requested name. The semantic analyzer must then choose from among the elements of the list based on context. When the context is not sufficient to decide, as in the call to print in Figure 3.11, then the semantic analyzer must announce an error. Most languages that allow overloaded enumeration constants allow the programmer to provide appropriate context explicitly. In Ada, for example, one can say

# EXAMPLE 3.23 Resolving ambiguous overloads

```
```ada
print(month'(oct));
```
```

In Modula-3 and C#, every use of an enumeration constant must be prefixed with a type name, even when there is no chance of ambiguity: