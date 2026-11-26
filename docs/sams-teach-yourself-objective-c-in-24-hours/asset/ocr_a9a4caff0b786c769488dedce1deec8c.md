# Dynamic Binding

id is the type of any class instance. As you see in the debugger, at runtime, the type of the instance that is assigned to an id variable is known. You can assign an id to another id, and you can pass them in and out of methods just as you would an integer or other typed variable. You are responsible for making certain that the actual types that are created and stored in an id variable are correct.

It is legal to send a message to id even if the underlying object cannot respond to it. (In fact, that is necessary.) If the object cannot respond to a message, it simply does not do so. This means that in the code shown here, you can send the display message to currencyConverter, which is of type id.

This code does not generate either compile or runtime errors:

```
[currencyConverter display];
```

This is an example of dynamic binding, one of the key features of Objective-C. This flexibility lets you write very sophisticated code that is put together with the specific objects involved at runtime.

It also enables you to create problems for yourself and others who modify your code. For cases in which you are not certain what you are dealing with, you can call class to get an object's class and you can check to see if it responds to specific selectors (method calls).

GO TO ▶ There is more on method calls at “Sending a Message to the Text Field” in Hour 6, “Exploring Messaging and a Testbed App,” p. 92.

# Creating an Instance Variable for CurrencyConverter with the Class Name

You can avoid these problems by using static typing. Instead of declaring the instance variable as type id, you can declare it specifically as type CurrencyConverter—the class that you have written and imported.

To declare it that way, you need to either use an @class declaration for your CurrencyConverter class or import the header file. Many developers consider the @class method more elegant. Figure 8.4 shows the interface file.

You do not need to make any changes to the implementation file. However, when you run the app and set a breakpoint before the allocation of the object, notice that although there still is no memory allocated for it, its type is CurrencyConverter, as shown in Figure 8.5.