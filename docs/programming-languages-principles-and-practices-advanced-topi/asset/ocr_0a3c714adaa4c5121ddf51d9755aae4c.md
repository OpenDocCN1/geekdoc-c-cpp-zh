the scope of the declarations of x and y is all of block B1 (including block B2), while the scope of the declarations of a and b is block B2 only.

One feature of block structure is that declarations in nested blocks take precedence over previous declarations. Consider the following example:

```
(1) int x;
(2) void p(
(3) char x;
(4) x = 'a'; /* assigns to char x */
(5) ...
(6) }
(7) main(
(8) x = 2; /* assigns to global x */
(9) ...
(10) }
```

The declaration of x in p (line 3) takes precedence over the global declaration of x (line 1) in the body of p. Thus, the global integer x cannot be accessed from within p. The global declaration of x is said to have a scope hole inside p, and the local declaration of x is said to shadow its global declaration. For this reason, a distinction is sometimes made between the scope and the visibility of a declaration. Visibility includes only those regions of a program where the bindings of a declaration apply, while scope includes scope holes (since the bindings still exist but are hidden from view). In C++, the scope resolution operator :: (double colon) can be used to access such hidden declarations (as long as they are global). For example:

```
int x;
void p(){
char x;
x = 'a'; // assigns to char x
::x = 42; // assigns to global int x
...
}
main(){
x = 2; // assigns to global x
...
}
```

This demonstrates the fact that operators and declaration modifiers can alter the accessibility and scope of declarations—a widespread phenomenon in programming languages. For example, Ada allows