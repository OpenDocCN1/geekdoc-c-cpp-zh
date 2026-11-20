referenced. At the same time, there are certain limitations to the static constructor as in the following:

+   Static constructors are parameterless.

+   Static constructors can't be overloaded.

+   There is no accessibility specified for Static constructors.

In the following example, the customer class has a static constructor that initializes the static field, and this constructor is called when the class is referenced in the Main () at line 26 is as in the following:⁴

```
using System;
namespace oops
{
    class customer
    {
        // Member Variables
        static private int x;
        //construtor for static
        initializing fields
        static customer()
        {
            x = 10;
        }
        //method for get static field
        static public void getData()
```