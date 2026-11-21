high-level languages were built. It has some odd properties. Each actual parameter is reevaluated every time it is used. MIN( f(), g() ) becomes ( (f()) < (g()) ? (f()) : (g()) ), which calls either f or g twice. (If by any chance a formal parameter is not used, the corresponding actual parameter is never evaluated.) The consequences can be especially odd if the actual parameters are expressions that have side effects; for example, MIN( a++, b++) increments either a or b twice.

One of the oddest properties of macro expansion is demonstrated by the following macro, which swaps two integers.

```
#define intswap(X,Y) { int temp=X; X=Y; Y=temp; }
```

The intswap macro defines a block containing a local variable named temp and uses that variable in the usual three-step swap. Most of the time, this macro works as expected. But consider this application:

```
int main() {
    int temp=1, b=2;
    intswap(temp,b);
    printf("%d, %d\n", temp, b);
}
```

This program prints the string "1, 2", showing that it does not swap the two variables. (See if you can figure out why, before reading on!)

The macro expansion shows why. Before the compiler sees the program, the preprocessing step expands the macro this way:

```
int main() {
    int temp=1, b=2;
    { int temp= temp ; temp = b ; b=temp; } ;
    printf("%d, %d\n", temp, b);
}
```

The actual parameter temp is evaluated in an environment that has a new, local definition of a variable called temp. This is a kind of behavior that programmers usually find surprising. They have the habit of thinking that the names of local variables in the called method are irrelevant to the caller. But macros are not methods, and the names of local variables in a macro body may be critically important to the caller.

This phenomenon has a name—capture. In any program fragment, an occurrence of a variable that is not statically bound within the fragment is free. For example, in this fragment, the occurrences of temp are bound while the occurrences of a and b are free: