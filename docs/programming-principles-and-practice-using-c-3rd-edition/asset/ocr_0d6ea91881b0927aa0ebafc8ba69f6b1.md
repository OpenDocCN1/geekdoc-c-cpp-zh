```
```cpp
let v1 = 7;
let v2 = 8;
```
```

There are logically two parts to defining a Variable with the name var with the value val:

+   [1] Check whether there already is a Variable called var in var_table.

+   [2] Add (var,val) to var_table.

We have no use for uninitialized variables. We defined the functions is_declared() and define_name() to represent those two logically separate operations:

```
```cpp
bool is_declared(string var)
{
    // is var already in var_table?
    for (const Variable& v : var_table)
        if (v.name == var)
            return true;
    return false;
}
```
```

```
```cpp
double define_name(string var, double val)
{
    // add (var,val) to var_table
    if (is_declared(var))
        error("declared twice");
    var_table.push_back(Variable(var,val));
    return val;
}
```
```

Adding a new Variable to a vector<Variable> is easy: that's what vector's push_back() member function does:

```
```cpp
var_table.push_back(Variable(var,val));
```
```

The Variable(var,val) makes the appropriate Variable and push_back(), then adds that Variable to the end of var_table. Given that, and assuming that we can handle let and name tokens, declaration() is straightforward to write:

```
```cpp
double declaration()
{
    // assume we have seen "let"
    // handle: name = expression
    // declare a variable called "name" with the initial value "expression"
    Token t = ts.get();
    if (t.kind != name)
        error("name expected in declaration");
    Token t2 = ts.get();
    if (t2.kind != "=")
        error("= missing in declaration of ", t.name);
```
```