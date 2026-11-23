```
.
var result = add(10, 20);
}
static Func<int, int, int> GetAdd() {
    return (x, y) => x + y;
}
```

Although appealing from a technical standpoint, this example doesn't really solve any problems. The same function is returned from every call to `GetAdd`, which is nothing special and could be achieved much more easily. Where it gets really interesting is when the creation of the function is dynamic, and for that purpose the support for closures is required.

# THE PROBLEM WITH SCOPE

In C#, the scope of variables is defined precisely. The details aren't relevant here, but the essence of it is that all code lives in methods in classes, and all variables exist only in and below the block where they are declared. Developers can choose where they put values they want to store away for later reuse. The decision typically depends on the purpose of the variable and also how much later any reuse is going to occur. A variable may end up being local to a method or to a class instance, or it can be almost global by being stored in a static class field.

Variables are changeable — the word “variable” gives it away. On the whole, functional programming in general doesn't like the idea of changeable values in programs (more about this in Chapter 16), and the more public a variable is, the greater the issues. In general, the guideline is to have no changeable values at all, and to store everything in the smallest possible scope. A pure function is expected to work only with values that are local to its own block, and access nothing outside its own scope and certainly nothing that can be changed from elsewhere.

Many programmers have an initial reaction to this idea that is best described as incredulity. But think about it — it's probably been a long time since somebody told you how global variables of the kind that C programs had, or Pascal ones, were a bad idea. Remember what the reasoning was like? “It's a bad idea to have global variables because there's a chance of collision, and maintainability is affected because it's hard to understand what these variables contain at any given point in time, when they are changed,” — or something very similar.

Having fields in classes that can be changed from any one of the methods in the class isn't much different from having global variables in your application. It's just the scope that's different. Yes, perhaps the problems of collision and maintainability resulting from having these variables aren't quite as great, especially if you keep your classes small and simple and well abstracted. But the problems of collision and maintainability remain, nevertheless. Unfortunately it often seems impossible to restrict values to the scope of functions. What if, during the initialization process, your application has a few values that are needed much later on, perhaps from more than one place in code? One possible answer is to take advantage of closures.