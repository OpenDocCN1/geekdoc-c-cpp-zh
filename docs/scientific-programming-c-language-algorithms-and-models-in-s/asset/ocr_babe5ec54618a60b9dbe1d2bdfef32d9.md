We invite the reader not to neglect this programming aspect and to actively apply it when learning how to program. Nevertheless, in this text it has sometimes willingly been left out to favor algorithmic and efficiency aspects.

# ## 7.5 Pointers to functions

We now treat the subject connecting variables of the pointer type to functions. We have already mentioned several times that the memory allocated to a program not only contains variables but also the program statements themselves. Each statement occupies one or more memory addresses and, in particular, there exists a memory address which is the function entry point. In C, this memory address is associated to the name of the function itself just like the basic address of an array is associated to the array name.

We can define a *pointer to a function* as a variable of the pointer type containing the address of the function to which it points. An example declaration of a function pointer is

```
int (*pf)();
```

where `pf` is a pointer variable pointing to a function *which currently is not yet defined* returning an integer. Note the particular syntax: the character `*` defines `pf` as a pointer, the second pair of parenthesis `()` associates `pf` to a function, the first couple of parentheses enclosing `*pf`, is necessary to avoid any ambiguity with the declaration

```
int *pf();
```

referring to a function with the name `pf` returning a pointer to an integer. A pointer to a function takes the same values as the pointer to any other type of variable. For example, in the code fragment

```
int defineInput(double *, int);
main(){
    int (*pf)();
    pf = &defineInput;
}
```

the pointer to a function `pf` contains the basic address of the memory space in which the function `defineInput` is loaded; this address is defined with the indirection operator `&` as for any other variable. Once the address of a function has been assigned to the pointer, we can use either one without