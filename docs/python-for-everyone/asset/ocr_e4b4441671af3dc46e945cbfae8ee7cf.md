Which display and checkAnswer method will the presentQuestion method call? If you look at the code of the presentQuestion method, you can see that these methods are executed on the self reference parameter. Remember, the self reference parameter is a reference to the object on which the method was invoked. In this case, self refers to an object of type ChoiceQuestion. Because dynamic method lookup, the ChoiceQuestion versions of the display and checkAnswer methods are called automatically. This happens even though the presentQuestion method is declared in the Question class, which has no knowledge of the ChoiceQuestion class. As you can see, polymorphism is a very powerful mechanism. The Question class supplies a presentQuestion method that specifies the common nature of presenting a question, namely to display it and check the response. How the displaying and checking are carried out is left to the subclasses.

# Abstract Classes

# Special Topic 10.4

![](bbox=[0.13, 0.34, 0.25, 0.44])

When you extend an existing class, you have the choice whether or not to override the methods of the superclass. Sometimes, it is desirable to force programmers to override a method. That happens when there is no good default for the superclass, and only the subclass programmer can know how to implement the method properly. Here is an example: Suppose the First National Bank of Python decides that every account type must have some monthly fees. Therefore, a deductFees method should be added to the Account class:

```
class Account :
    ...
    def deductFees(self) :
        ...
```

But what should this method do? Of course, we could have the method do nothing. But then a programmer implementing a new subclass might simply forget to implement the deductFees method, and the new account would inherit the do-nothing method of the superclass. There is a better way—specify that the deductFees method is an abstract method. An abstract method has no implementation. This forces the implementors of subclasses to specify concrete implementations of this method. (Of course, some subclasses might decide to implement a do-nothing method, but that is their choice—not a silently inherited default.)

A class that contains at least one abstract method is known as an abstract class. A class that contains no abstract methods is sometimes called a concrete class.

In Python, there is no explicit way to specify that a method is an abstract method. Instead, the common practice among Python programmers is to have the method raise a NotImplementedError exception as its only statement:

```
class Account :
    ...
    def deductFees(self) :
        raise NotImplementedError
```

That way, if the user of the class attempts to invoke the method of the superclass, the exception will be raised to flag the missing implementation.

> An abstract method is a method whose implementation is not specified.

Although this allows you to create an object of the superclass or subclass, fully testing the implementation should discover any abstract methods that are not properly implemented. In other object-oriented languages, the missing implementation is discovered at compile time because you are not allowed to create an instance of a class that contains an abstract method.

The reason for using abstract classes is to force programmers to create subclasses. By specifying certain methods as abstract, you avoid the trouble of coming up with useless default methods that others might inherit by accident.