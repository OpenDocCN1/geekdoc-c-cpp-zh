```
//****************************************************
// This program prints Hello World!
//
#include <iostream>
using namespace std;
int main()
{
    cout << "Hello World!";
    return 0;
}
```

Now, let's try making our change, substituting “Universe” for “World”—in two places. We must also change the documentation. Here’s the revised application, with “Universe” substituted for “World”.

```
//****************************************************
// This program prints Hello Universe!
//
#include <iostream>
using namespace std;
int main()
{
    cout << "Hello Universe!";
    return 0;
}
```

![](bbox=[0.145, 0.53, 0.85, 0.59])

Is that it? Could it really be as simple as changing one word? Well, actually no. We edited our existing Hello World code file, and when we saved it, we overwrote the existing application, so we no longer have the original code. It’s always a good idea to keep the working version of a program separate from a new version. That way, we have a working baseline to compare against the new version. And if things really go wrong with our modifications, we have a place to go back to, and start over.

To correct this situation, we really should have created a new project, perhaps called HelloUniverse, and copied the code from our existing project into the new one. Then we can edit the fifth line, and save the change without affecting the original.

# Software Maintenance Tips

+   1. Check that the existing code works as claimed.
+   2. Make changes to a copy of the existing code.
+   3. A maintenance task isn’t necessarily complete once the desired functionality has been achieved. Change related aspects of the program to leave clean, consistent code for the next programmer who has to do maintenance.
+   4. Keeping backup copies of code is also useful in developing new programs. Before