```
odd (i);
} while (i!=0);
return 0;
}
```

```
void odd (int a)
{
if ((a%2)!=0) cout << "Number is
odd.\n";
else even (a);
}
```

```
void even (int a)
{
if ((a%2)==0) cout << "Number is
even.\n";
else odd (a);
}
```

This example is indeed not an example of efficiency. I am sure that at this point you can already make a program with the same result, but using only half of the code lines that have been used in this example. Anyway this example illustrates how prototyping works. Moreover, in this concrete example the prototyping of at least one of the two functions is necessary in order to compile the code without errors.

The first things that we see are the declaration of functions odd and even:

```
void odd (int a);
void even (int a);
```

This allows these functions to be used before they are defined, for example, in main, which now is located where some people find it to be a more logical place for the start of a program: the beginning of the source code.

Anyway, the reason why this program needs at least one of the functions to be declared before it is defined is because in odd there is a call to even and in even there is a call to odd. If none of the two functions had been