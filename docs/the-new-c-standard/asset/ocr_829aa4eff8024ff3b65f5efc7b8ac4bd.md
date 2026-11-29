**Commentary** The order in which the sequence points at the end of full expressions occur is fully defined by a programs flow of control. Unlike the ordering of sequence points within a full expression (assuming there is more than one), which occur in one of several possible orderings.

**Coding Guidelines** The guideline recommendation dealing with sequence point evaluation ordering applies to sequence points within a full expression. The sequence point at the end of full expressions occurs in the same order for all implementations.

**Forward references:** expression and null statements (6.8.3), selection statements (6.8.4), iteration statements (6.8.5), the return statement (6.8.6.4).

# ## 6.8.1 Labeled statements

```
labeled-statement:
identifier : statement
case constant-expression : statement
default : statement
```

# ## Commentary

Case ranges of the form, *lo .. hi*, were seriously considered, but ultimately not adopted in the Standard on the grounds that it added no new capability, just a problematic coding convenience. The construct seems to promise more than it could be mandated to deliver:

+   - A great deal of code or jump table space might be generated for an innocent-looking case range such as 0 ... 65535.
+   - The range 'A' ... 'Z' would specify all the integers between the character code for "upper-case-A" and that for "upper-case-Z". In some common character sets this range would include non-alphabetic characters, and in others it might not include all the alphabetic characters, especially in non-English character sets.

No serious consideration was given to making switch more structured, as in Pascal, out of fear of invalidating working code.

When source code oriented symbolic debuggers (i.e., the ability to refer to lines in the source) are not available labels are sometimes used as a means of associating a symbol with a known point in the code.

# ## Other Languages

Some languages (e.g., Fortran and Pascal) require that labels be digit, rather than alphabetic, character sequences.

Languages in the Pascal family do not classify *case*, or any equivalent to *default*, as a label. They are usually defined as part of the syntax of the selection statement in which they appear. Ada intentionally differentiates visually between statement labels and case labels. An identifier that is a statement label is required to appear between the tokens << and >>. Some languages use *else* or *otherwise* rather than *default* in their selection statements.

# ## Common Implementations

Some implementations (e.g., gcc and Code Warrior[942]) support case ranges as an extension.