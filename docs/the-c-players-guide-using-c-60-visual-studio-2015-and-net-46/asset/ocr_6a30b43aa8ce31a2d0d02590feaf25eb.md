the contents of the variable or rewrite the contents of the variable with new stuff. When you do this, the variable itself doesn't need to change, just the contents in the box.

Each variable is given a name and a type. The name is what you'll use in your program to access it by reading its contents or putting new stuff in it.

The variable's type indicates what kind of information you can put in it. C# has a large assortment of types that you can use, including a variety of integer types, floating point (real valued) types, characters, strings (text), Boolean (true/false), and a whole lot more.

In C#, types are a really big deal. Throughout this book, we'll spend a lot of time learning how to work with different types, change things from one type to another, and ultimately building our own types from the ground up.

In the next chapter, we'll get into types in great detail. For now, though, let's look at the basics of how to create a variable.

# Creating Variables

Let's make our first variable. The process of creating a variable is called declaring a variable.

Let's start by going to Visual Studio and creating a brand new console project, just like we did with the Hello World project, back in Chapter 3. Inside of the Main method, add the following single line of code:

```
int score;
```

So your code should looks something like this:

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Variables
{
    class Program
    {
        static void Main(string[] args)
        {
            int score;
        }
    }
}
```

Congratulations! You've made your first variable! When you declare a variable, the computer knows that it will need to reserve a place in memory for this variable.

As you can see, when you declare a variable, you need to indicate the variable's name and type. This one line has both of those parts on it. The first part you see here is int. This is the variable's type. We'll look at the different types that are available in a minute, but for now all we need to know is that the int type is for storing integers. (In case you don't remember from math class, integers are whole numbers and their negatives, so 0, 1, 2, 3, 4, ... and -1, -2, -3, -4, ...) Because we've made a variable

![](bbox=[0.05, 0.85, 0.25, 0.95])