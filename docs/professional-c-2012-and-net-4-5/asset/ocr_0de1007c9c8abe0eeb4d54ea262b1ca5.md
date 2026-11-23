There are a few rules that you need to follow:

+   > The variable must be initialized. Otherwise, the compiler doesn't have anything from which to infer the type.
+   > The initializer cannot be null.
+   > The initializer must be an expression.
+   > You can't set the initializer to an object unless you create a new object in the initializer.

We examine this more closely in the discussion of anonymous types in Chapter 3, “Objects and Types.”

After the variable has been declared and the type inferred, the variable’s type cannot be changed. When established, the variable’s type follows all the strong typing rules that any other variable type must follow.

# Variable Scope

The scope of a variable is the region of code from which the variable can be accessed. In general, the scope is determined by the following rules:

+   > A field (also known as a member variable) of a class is in scope for as long as its containing class is in scope.
+   > A local variable is in scope until a closing brace indicates the end of the block statement or method in which it was declared.
+   > A local variable that is declared in a for, while, or similar statement is in scope in the body of that loop.

# Scope Clashes for Local Variables

It’s common in a large program to use the same variable name for different variables in different parts of the program. This is fine as long as the variables are scoped to completely different parts of the program so that there is no possibility for ambiguity. However, bear in mind that local variables with the same name can’t be declared twice in the same scope. For example, you can’t do this:

```
int x = 20;
// some more code
int x = 30;
```

Consider the following code sample:

```
using System;
namespace Wrox.ProCSharp.Basics
{
    public class ScopeTest
    {
        public static int Main()
        {
            for (int i = 0; i < 10; i++)
            {
                Console.WriteLine(i);
                // I goes out of scope here
                // We can declare a variable named i again, because
                // there’s no other variable with that name in scope
                for (int i = 9; i >= 0; i--)
                {
                    Console.WriteLine(i);
                    // I goes out of scope here.
                }
                return 0;
            }
        }
    }
}
```