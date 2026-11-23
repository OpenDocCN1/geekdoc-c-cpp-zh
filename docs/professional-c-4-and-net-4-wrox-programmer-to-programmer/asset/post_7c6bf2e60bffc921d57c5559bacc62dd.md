
param += " and this was added to the string.";
return param;
};
Console.WriteLine(anonDel("Start of string"));
}
}

code snippet AnonymousMethods/Program.cs

The delegate `Func<string, string>` takes a single string parameter and returns a string. `anonDel` is a variable of this delegate type. Instead of assigning the name of a method to this variable, a simple block of code is used, prefixed by the delegate keyword, followed by a string parameter.

As you can see, the block of code uses a method-level string variable, `mid`, which is defined outside of the anonymous method and adds it to the parameter that was passed in. The code then returns the string value. When the delegate is called, a string is passed in as the parameter and the returned string is output to the console.

The benefit of using anonymous methods is to reduce the amount of code you have to write. You don't have to define a method just to use it with a delegate. This becomes very evident when defining the delegate for an event. (Events are discussed later in this chapter.) This can help reduce the complexity of code, especially where there are several events defined. With anonymous methods, the code does not perform faster. The compiler still defines a method; the method just has an automatically assigned name that you don't need to know.

A couple of rules must be followed when using anonymous methods. You can't have a jump statement (`break`, `goto`, or `continue`) in an anonymous method that has a target outside of the anonymous method. The reverse is also true — a jump statement outside the anonymous method cannot have a target inside the anonymous method.

Unsafe code cannot be accessed inside an anonymous method. Also, `ref` and `out` parameters that are used outside of the anonymous method cannot be accessed. Other variables defined outside of the anonymous method can be used.

If you have to write the same functionality more than once, don't use anonymous methods. In this case, instead of duplicating the code, writing a named method is the preferred way. You only have to write it once and reference it by its name.

Beginning with C# 3.0, you can use Lambda expressions instead of writing anonymous methods.

## LAMBDA EXPRESSIONS

Since C# 3.0, you can use a new syntax for assigning code implementation to delegates: Lambda expressions. Lambda expressions can be used whenever you have a delegate parameter type. The previous example using anonymous methods is changed here to use a Lambda expression.

```
using System;

namespace Wrox.ProCSharp.Delegates
{
    class Program
    {
        static void Main()
        {
            string mid = ", middle part,";
            Func<string, string> lambda = param =>
            {
                param += mid;
                param += " and this was added to the string.";
                return param;
            };
            Console.WriteLine(lambda("Start of string"));
        }
    }
}
```

code snippet LambdaExpressions/Program.cs

The left side of the Lambda operator => lists the parameters needed. The right side following the Lambda operator defines the implementation of the method that is assigned to the variable lambda.

### Parameters

With Lambda expressions there are several ways to define parameters. If there's only one parameter, just the name of the parameter is enough. The following Lambda expression uses the parameter named s. Because the delegate type defines a string parameter, s is of type string. The implementation invokes the String.Format() method to return a string that is finally written to the console when the delegate is invoked: change uppercase TEST.

```
Func<string, string> oneParam = s => String.Format(
    "change uppercase {0}", s.ToUpper());
Console.WriteLine(oneParam("Test"));
```

If a delegate uses more than one parameter, you can combine the parameter names inside brackets. Here the parameters x and y are of type double as defined by the Func<double, double, double> delegate:

```
Func<double, double, double> twoParams = (x, y) => x * y;
Console.WriteLine(twoParams(3, 2));
```

For convenience, you can add the parameter types to the variable names inside the brackets:

```
Func<double, double, double> twoParamsWithTypes =
    (double x, double y) => x * y;
Console.WriteLine(twoParamsWithTypes(4, 2));
```

### Multiple Code Lines

If the Lambda expression consists of a single statement, a method block with curly brackets and a return statement is not needed. There's an implicit return added by the compiler:

```
Func<double, double> square = x => x * x;
```

It's completely legal to add curly brackets, a return statement, and semicolons. Usually it's just easier to read without:

```
Func<double, double> square = x =>
{
    return x * x;
}
```

However, if you need multiple statements in the implementation of the Lambda expression, curly brackets and the return statement are required:

```
Func<string, string> lambda = param =>
{
    param += mid;
    param += " and this was added to the string.";
    return param;
};
```

### Variables Outside of the Lambda Expression

With Lambda expressions you can access variables outside the block of the Lambda expression. This is a great feature but can also be very dangerous if not used correctly.

In the example here, a Lambda expression of type Func<int, int> requires one int parameter and returns an int. The parameter for the Lambda expression is defined with the variable x. The implementation also accesses the variable someVal that is outside the Lambda expression. As long as you do not think that the Lambda expression creates a new method that is used later when x is invoked, this might not look confusing at all. Looking at this code block the returned value calling f should be the value from x plus 5, but this might not be the case:

```
int someVal = 5;
Func<int, int> f = x => x + someVal;
```

Assuming the variable someVal is later changed, and then the Lambda expression invoked, the new value of someVal is used. The result here invoking f(3) is 10:

```
someVal = 7;
Console.WriteLine(f(3));
```

In particular, when the Lambda expression is invoked by a separate thread you might not know when the invocation happened and thus what value the outside variable currently has.

Now you might wonder how it is possible at all to access variables outside of the Lambda expression from within the Lambda expression. To understand this, look at what the compiler does when you define a Lambda expression. With the Lambda expression x => x + someVal, the compiler creates an anonymous class that has a constructor to pass the outer variable. The constructor depends on how many variables you access from the outside. With this simple example, the constructor accepts an int. The anonymous class contains a field and a method that has the implementation as was defined by the Lambda expression, with the parameters and return type.

```
public class AnonymousClass
{
    private int someVal;
    public AnonymousClass(int someVal)
    {
        this.someVal = someVal;
    }
    public int AnonymousMethod(int x)
    {
        return x + someVal;
    }
}
```

Using the Lambda expression and invoking the method creates an instance of the anonymous class and passes the value of the variable from the time when the call is made.

Lambda expressions can be used any place where the call is a delegate. Another use of Lambda expressions is when the type is Expression or Expression<T>. Here the compiler creates an expression tree. This feature is discussed in Chapter 11, “Language Integrated Query.”

## EVENTS

Events are based on delegates and offer a publish/subscribe mechanism to delegates. You can find events everywhere across the framework. In Windows applications, the `Button` class offers the `Click` event. This type of event is a delegate. A handler method that is invoked when the `Click` event is fired needs to be defined, with the parameters as defined by the delegate type.

In the code example shown in this section, events are used to connect `CarDealer` and `Consumer` classes. The `CarDealer` offers an event when a new car arrives. The `Consumer` class subscribes to the event to get informed when a new car arrives.

### Event Publisher

Start with a `CarDealer` class that offers a subscription based on events. `CarDealer` defines the event named `NewCarInfo` of type `EventHandler<CarInfoEventArgs>` with the `event` keyword. Inside the method `NewCarInfo()` the event `NewCarInfo` is fired:

```
using System;

namespace Wrox.ProCSharp.Delegates
{
   public class CarInfoEventArgs: EventArgs
   {
      public CarInfoEventArgs(string car)
      {
         this.Car = car;
      }

      public string Car { get; private set; }
   }

   public class CarDealer
   {
      public event EventHandler<CarInfoEventArgs> NewCarInfo;

      public void NewCar(string car)
      {
         Console.WriteLine("CarDealer, new car {0}", car);
         if (NewCarInfo != null)
            NewCarInfo(this, new CarInfoEventArgs(car));
      }
   }
}
```

*code snippet EventsSample/CarDealer.cs*

The class `CarDealer` offers the event `NewCarInfo` of type `EventHandler<CarInfoEventArgs>`. As a convention, events typically use methods with two parameters where the first parameter is an object and contains the sender of the event, and the second parameter gives information about the event. The second parameter is different for various event types. .NET 1.0 defined several hundred delegates for events for all different data types. That's no longer necessary with the generic delegate `EventHandler<T>`. EventHandler<TEventArgs> defines a handler that returns `void` and accepts two parameters. With `EventHandler<TEventArgs>`, the first parameter needs to be of type `object`, and the second parameter is of type `T`. `EventHandler<TEventArgs>` also defines a constraint on `T`: it must derive from the base class `EventArgs`, which is the case with `CarInfoEventArgs`:
