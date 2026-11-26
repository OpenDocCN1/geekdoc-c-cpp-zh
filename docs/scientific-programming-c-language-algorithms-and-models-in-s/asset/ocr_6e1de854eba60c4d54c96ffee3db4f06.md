containing an empty statement. The next statement is interpreted as a normal statement following the if. Thus, it is executed even in case the logical value is false. Writing

```
if (tc < -273.16); printf("Warning! T<0 K...\n");
```

the program behaves the same way independently of the value of tc and always prints the warning message even if tc has an acceptable value. This error is usually avoided by using curly brackets. Therefore, we shall always write

```
if (tc < -273.16) {
    printf("Warning! T<0 K...\n");
}
```

Another common error consists in mixing up the assignment  and the comparison  operator. Indeed, quite often a condition like the following is included

```
if (a = 5) {
    ... statements ...
}
```

In this case the error is due to the use of the assignment operator  instead of the comparison operator . In C, every logical or mathematical expression has a value equal to the result of the expression. In this case, the  operator assigns the value 5 to the variable a. Therefore, the result of the expression included between parentheses is 5. In Section 1.6 we saw that the logical value true is represented in the memory by a bit sequence containing at least one 1. Therefore, in this case the expression is always equal to true and the condition is always satisfied. Moreover, the value of the variable a is always changed to 5 after this statement is executed. Note that from a syntactical point of view, the expression is correct. Indeed, the compiler would easily finish its job without warning about any possible disaster this expression might entail.

We now reformulate the Listing 3.7 with the selection control structure in order to avoid recompilation each time we want to change the type of conversion. Consider the Listing 4.2.