You declare a delegate using the keyword delegate, followed by an ordinary method declaration that includes a return type, method name, and argument list. For example, by entering the following statement, you can declare a delegate named GreetingDelegate(), which accepts a string argument and returns nothing:

```
delegate void GreetingDelegate(string s);
```

The GreetingDelegate can encapsulate any method as long as it has a void return type and a single string parameter. Any delegate can encapsulate any method that has the same return type and parameter list as the delegate. If you declare the delegate and then write a method with the same return type and parameter list, you can assign an instance of the delegate to represent it. For example, the following Hello() method is a void method that takes a string parameter:

```
public static void Hello(string s)
{
    Console.WriteLine("Hello, {0}!", s);
}
```

Because the Hello() method matches the GreetingDelegate definition, you can assign a reference to the Hello() method to a new instance of GreetingDelegate, as follows:

```
GreetingDelegate myDel = new GreetingDelegate(Hello);
```

Once the reference to the Hello() method is encapsulated in the delegate myDel, each of the following statements will result in the same output: “Hello, Kim!”.

```
Hello("Kim");
myDel("Kim");
```

In this example, the ability to use the delegate myDel does not seem to provide any benefits over using a regular method call to Hello(). If you have a program in which you pass the delegate to a method, however, the method becomes more flexible; you gain the ability to send a reference to an appropriate method you want to execute at the time.

For example, Figure 13-6 shows a Greeting class that contains Hello() and Goodbye() methods. The Main() method declares two delegates named firstDel and secondDel. One is instantiated using the Hello() method, and the other is instantiated using the Goodbye() method. When the Main() method calls GreetMethod() two times, it passes a different method and string each time. Figure 13-7 shows the output.