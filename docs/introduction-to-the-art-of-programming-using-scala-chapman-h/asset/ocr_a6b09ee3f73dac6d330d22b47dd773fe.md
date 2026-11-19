large methods or to extract code into a method when you find that you need to use it more than you originally believed. Simply highlight the code you want in the method and select this option. It will figure out the parameters that are needed and you just pick a name.

The built-in refactoring tools in IDEs like Eclipse can make certain types of changes remarkably easy. The most important aspect of this is that they reduce the barrier so that you really have no excuse to not use them. If you leave a poorly named variable or method in your code, or if you decide to live with a method that is 200 lines long, you are simply being lazy.

# 27.2.2 Introduce Null Object

Not all refactoring methods are quite so easy to perform. Some will require a bit of effort on your part, but when they are called for, they are definitely worth it. To see this, we can consider one of the exercises from chapter 25 where you were asked to write a doubly-linked list without using a sentinel. If you actually went through that exercise you found that the code wound up being a nest of conditionals set up to deal with the boundary cases where a prev or next reference was null. This type of special case coding to deal with null references is fairly common. So common, in fact, that there is a refactoring method specifically for dealing with it called, “Introduce Null Object.” As the name implies, the goal is to introduce an object that is used in place of null references. This object should have methods on it that basically are stubs with limited functionality. You want to do this if you find that your code has many lines that look something like this.

```
if(ref==null) ...
```

The sentinel played the role of a Null Object in the doubly-linked list. An even better example is Nil for the immutably singly-linked list. You could theoretically make an immutable singly-linked list without making a Nil object. Instead, the lists would be terminated with null references as they were for our mutable singly-linked list. Such code tends to be far messier to write and to work with, making it harder to debug and to maintain. We will see another usage of a Null Object in chapter 29 when we make our immutable binary search tree.

# 27.2.3 Add and Remove Parameter

The code we wrote back in chapter 25 used the Null Objects initially, we did not have to refactor for it. Describing such a refactoring would be challenging. To make it more clear how this might work, consider the “Add Parameter” refactoring. The idea here is that you have written a method that takes a certain list of parameters. As an example, consider a method that logs employee pay. This might be part of some larger application used by a company. The current version looks like this.

```
def logHours(employeeID:ID, hoursWorked:Int, wagesPaid:Int) = {
// Stuff to do logging
}
```

It works and everything is fine until it is determined that the logs need to include additional information to comply with some new government regulation. For example, maybe this is a large, multinational corporation and they have to also keep records of what location the employee was working at for those hours. Clearly this is going to require changes to the