grees of ease – in all languages. The language technicalities, however, are specific to a given language. Fortunately, programming languages do not develop in a vacuum, so much of what you learn here will have reasonably obvious counterparts in other languages. In particular, C++ belongs to a group of languages that also includes C (Chapter 27), Java, and C#, so quite a few technicalities are shared with those languages.

Note that when we are discussing language-technical issues, we deliberately use nondescriptive names, such as f, g, X, and y. We do that to emphasize the technical nature of such examples, to keep those examples very short, and to try to avoid confusing you by mixing language technicalities and genuine program logic. When you see nondescriptive names (such as should never be used in real code), please focus on the language-technical aspects of the code. Technical examples typically contain code that simply illustrates language rules. If you compiled and ran them, you’d get many “variable not used” warnings, and few such technical program fragments would do anything sensible.

Please note that what we write here is not a complete description of C++’s syntax and semantics – not even for the facilities we describe. The ISO C++ standard is 756 pages of dense technical language and The C++ Programming Language by Stroustrup is 1000+ pages of text aimed at experienced programmers. We do not try to compete with those in completeness and comprehensiveness; we compete with them in comprehensibility and value for time spent reading.

# 8.2 Declarations and definitions

A declaration is a statement that introduces a name into a scope (§8.4)

+   - specifying a type for what is named (e.g., a variable or a function)
+   - optionally, specifying an initializer (e.g., an initializer value or a function body)

For example:

```
int a = 7;          // an int variable
const double cd = 8.7; // a double-precision floating-point constant
double sqrt(double);   // a function taking a double argument
                      // and returning a double result
vector<Token> v;     // a vector-of-Tokens variable
```

Before a name can be used in a C++ program, it must be declared. Consider:

```
int main()
{
    cout << f(i) << '\n';
}
```