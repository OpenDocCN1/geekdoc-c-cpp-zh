One clever trick is to put a comment at the bottom of the curly braces.

![](bbox=[0.15, 0.12, 0.85, 0.15])

With the comment at the bottom, when your code is folded it will have a title so you can identify what the code does. Organizing your code is something that comes after quite a lot of practice. Eventually you'll end up coming up with schemes of your own to help keep your code organized. No suggestions on how to organize code have been made. Tools and systems have been introduced, but no style has been recommended. I'll leave the specific style up to you to make your own decisions on.

# 4.8.4 What We've Learned

Encapsulation describes a system by which a variable's scope is defined. Depending on where a variable is declared, the scope of the variable changes. Encapsulation prevents variables from overlapping when they're used. Encapsulation, therefore, allows one function to operate independently from another function without our needing to worry about a variable's name being reused.

We'll cover more situations where scope becomes a useful tool to help classes message one another. Encapsulation and scope define a major principle of object oriented programming, and understanding this concept is important to learning how to write C#.

# 4.9 This

What happens when a class needs to refer to objects in itself? In most cases, a class can use its own properties and fields and not get confused what variable is being referred to. For instance, we can take a look at a basic class that has the following.

```
int someInt = 0;
void AssignInt(int i)
{
    someInt = i;
}
```

Here, we have someInt defined at the class scope. We've have a function that assigns the someInt to i. There are no problems with this setup. On the other hand, should the AssignInt be modified to look like the following:

# 4.9.1 A Basic Example

In the KeywordThis Scene open the KeywordThis script found on the KeywordThis object. Looking at the AssignInt function, there's no confusion with the assignment of someInt. The situation changes when the parameter name in AssignInt changes to someInt.

```
void AssignSomeInt(int someInt)
{
    someInt = someInt;
}
```