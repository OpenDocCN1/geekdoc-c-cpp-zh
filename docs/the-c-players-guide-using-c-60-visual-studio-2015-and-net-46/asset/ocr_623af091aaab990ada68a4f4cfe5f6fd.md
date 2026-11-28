+   -   **Method Scope**: Accessible throughout the method.
+       -   **Block Scope**: Accessible through only a particular block (like a `for` loop).

# Name Hiding

One interesting thing that you can do in C# is name a parameter or local variable (which has method scope or block scope) the exact same thing as something that has class scope. While making our class, remember that we made an instance variable called `title`, which has class scope, and is accessible throughout the class. Then, in our constructor, we had a parameter that is also called `title`, which has method scope and is valid only throughout the method/constructor.

This leads to a situation called *name hiding*. We have a class-scoped instance variable called `title`, but we also have a method-scoped parameter called `title`. So when we refer to `title` inside of this constructor (or method), which of the two is it referring to? The one with the smaller scope—in this case, the parameter, which has method scope.

So we create a situation where one variable “hides” another variable, because they have the same name. That’s all fine and good, but what if we want to access the one in the larger scope? The instance variable?

Well, there are a few ways to address this. One is to just call the two variables different names, so there’s no hiding going on. For instance, we could have called the parameter `bookTitle` instead of `title`. But it is a bit of a hassle to always be trying to think of similar but different names for two variables that store the same information, but at different levels.

A second approach is to name all of your instance variables in a specific way, so that you always know what you’re referring to, while still being consistent. For instance, start all of your instance variable names with `m_`. (The ‘m’ is for “member” here.) So your instance variables would be `m_author`, `m_title`, `m_pages`, and `m_wordCount`. If you do this, you’ll successfully avoid name hiding, and because it is systematic, you’ll always know what belongs where.

Let me be clear on this point: the `m_` approach is fairly common, and a lot of people use it. But it has a few certain disadvantages that tend to drive me away from it. Most importantly, it kills readability. One of the biggest challenges with programming is that it is much easier to write code than it is to read code. When you see all of these `m_`’s floating around, you have to mentally remove it to know what the variable does. And if you’re ever reading the code out loud (discussing it with another programmer) you always have to say “em underscore title” when you’re referring to `m_title`. But like I said, this is fairly common, and if that’s what your likes, go for it.

There’s a third approach that I, personally, prefer. This is the way that I’ll be doing things throughout this book. This third approach is to name the instance variable and the local variable or parameter the same thing, allow name hiding to happen, and use the **this** keyword whenever you want to refer to the instance variable if there happens to be a name collision. Which brings us to...

# The `this` Keyword

Any time that you are inside of a class, you can get access to all of the class’s members, including its methods and instance variables, by using the **this** keyword. **this** is a reference to the current object that you are inside of. So coming back to our `Book` example, anywhere throughout the class, including the constructor that we just added, we can say **this.author** to get access to the `author` instance variable. This also works with methods, so you can call another method that belongs to the class by doing **this.MethodName()**.