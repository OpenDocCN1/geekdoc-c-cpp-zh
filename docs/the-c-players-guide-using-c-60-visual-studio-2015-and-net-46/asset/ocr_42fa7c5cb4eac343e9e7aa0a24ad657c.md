```
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace HelloWorld
{
    class Program
    {
        static void Main(string[] args)
        {
        }
    }
}
```

In a minute we'll discuss what all of that does, but for now let's go ahead and make our first change—adding something that will print out the message "Hello World!"

Right in the middle of that code, you'll see three lines that say `static void Main(string[] args)` then a starting curly brace ({) and a closing curly brace (}). We want to add our new code right between the two curly braces.

Here's the line we want to add:

```
Console.WriteLine("Hello World!");
```

So now our program's full code should look like this:

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace HelloWorld
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello World!");
        }
    }
}
```

We've completed our first C# program! Easy, huh?

> **Try It Out!**
> 
> **Hello World!** It's impossible to understate how important it is to actually _do_ the stuff outlined in this chapter. Simply reading text just doesn't cut it. In future chapters, most of these _Try It Out!_ sections will contain extra things to do, beyond the things described in the actual body of the chapter. But for right now, it is very important that you simply go through the process explained in this chapter. The chapter itself is a _Try It Out!_
> 
> So follow through this chapter, one step at a time, and make sure you're understanding the concepts that come up, at least at a basic level.