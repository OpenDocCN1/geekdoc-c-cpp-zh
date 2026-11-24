```
void calculate()
{
 while (cin)
 try {
 cout << prompt;
 Token t = ts.get();
 while (t.kind == print) t=ts.get(); // first discard all "prints"
 if (t.kind == quit) return; // quit
 ts.putback(t);
 cout << result << statement() << endl;
 }
 catch (exception& e) {
 cerr << e.what() << endl; // write error message
 clean_up_mess();
 }
}
```

We now have to write declaration(). What should it do? It should make sure that what comes after a let is a Name followed by a = followed by an Expression. That's what our grammar says. What should it do with the name? We should add a Variable with that name string and the value of the expression to our vector<Variable> called var_table. Once that's done we can retrieve the value using get_value() and change it using set_value(). However, before writing this, we have to decide what should happen if we define a variable twice. For example:

```
let v1 = 7;
let v1 = 8;
```

We chose to consider such a redefinition an error. Typically, it is simply a spelling mistake. Instead of what we wrote, we probably meant

```
let v1 = 7;
let v2 = 8;
```

There are logically two parts to defining a Variable with the name var with the value val:

+   1. Check whether there already is a Variable called var in var_table.
+   2. Add (var,val) to var_table.

We have no use for uninitialized variables. We defined the functions is_declared() and define_name() to represent those two logically separate operations: