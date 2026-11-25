```
void set_value(string s, double d)
// set the Variable named s to d
{
    for (Variable& v : var_table)
        if (v.name == s) {
            v.value = d;
            return;
        }
    error("trying to write undefined variable ", s);
}
```

Did you notice the & in the last two functions? It means that v is a reference to a Variable in the var_table, rather than a copy of one. For set_value, that's essential because giving a new value to a copy, to something not in the table, would be useless. References are essential for many important programming techniques. They will be presented in detail in §7.4 and §16.2.

We can now read and write “variables” represented as Variables in var_table. How do we get a new Variable into var_table? What does a user of our calculator have to write to define a new variable and later to get its value? We could consider C++’s notation

```
double var = 7.2;
```

That would work, but all variables in this calculator hold double values, so saying “double” would be redundant. Could we make do without an explicit “declaration indicator”? For example:

```
var = 7.2;
```

Possibly, but then we would be unable to tell the difference between the declaration of a new variable and a spelling mistake:

```
var1 = 7.2;    // define a new variable called var1
var1 = 3.2;    // define a new variable called var2
```

Oops! Clearly, we meant var2 = 3.2; but we didn’t say so (except in the comment). We could live with this, but we’ll follow the tradition in languages, such as C++, that distinguishes declarations (with initializations) from assignments. We could use double, but for a calculator we’d like something short, so – drawing on another old tradition – we choose the keyword let

```
let var = 7.2;
```

The grammar would be

+   Calculation:
+       Statement
+       Print
+       Quit
+       Calculation Statement

+   Statement:
+       Declaration
+       Expression