```
double pi = Math.PI;
```

```
using System;
Change 'Math' to 'System.Math'.
Generate property 'Program.Math'
Generate field 'Math' in 'Program'
Generate read-only field 'Program.Math'
Generate local 'Math'
Generate class for 'Math' in 'CreatingClasses' (in new file)
Generate class for 'Math' in 'CreatingClasses'
Generate class for 'Math' in 'Program'
Generate new type...
```

Clicking on using System; will automatically add a using directive for you. (Clicking on the second option there will automatically change your code to use the fully qualified name.)

This makes it so you don't have to memorize or hunt down the namespace that things are in because Visual Studio figures it out for you. You don't even need to leave what you were working on to do it.

I should also point out that there's a keyboard shortcut to get this to pop up: Ctrl + . (the period key).

If you are using a type name that is in multiple namespaces, the little drop down box may have multiple choices in it. If so, you'll need to be sure to choose the right one. Choosing the wrong one is often a quick way to a wasted hour and a bad headache.

# Name Collisions

On a few rare occasions, you'll add using directives for two namespaces that both contain a type with the same name. This is called a name collision because the unqualified name is ambiguous. In this case, even though you have using directives for an unqualified name, it still can't figure it out.

One solution to this is to just go back to fully qualified names. That tends to be my preferred solution. It keeps things clear and unambiguous. But there's another way to deal with name collisions: aliases.

# Using Aliases to Solve Name Collisions

You can also use an alias to solve the problem of a name collision. An alias is a way to create a new name for an existing type name. You can think of it like a nickname.

To illustrate, imagine you have the following code, which won't compile because C is a name collision:

```
using N1;
using N2;

namespace N1
{
    public class C { }
}

namespace N2
{
    public class C { }
}
```