
The method Swap<T>() defines T as a generic type that is used for two arguments and a variable temp:

```
void Swap<T>(ref T x, ref T y)
{
    T temp;
    temp = x;
    x = y;
    y = temp;
}
```

A generic method can be invoked by assigning the generic type with the method call:

```
int i = 4;
int j = 5;
Swap<int>(ref i, ref j);
```

However, because the C# compiler can get the type of the parameters by calling the Swap() method, it is not required to assign the generic type with the method call. The generic method can be invoked as simply as non-generic methods:

```
int i = 4;
int j = 5;
Swap(ref i, ref j);
```

## Generic Methods Example

Here's an example where a generic method is used to accumulate all elements of a collection. To show the features of generic methods, the following Account class that contains Name and Balance properties is used:

```
public class Account
{
    public string Name { get; private set; }
    public decimal Balance { get; private set; }

    public Account(string name, decimal balance)
    {
        this.Name = name;
        this.Balance = balance;
    }
}
```

code snippet GenericMethods/Account.cs

All the accounts where the balance should be accumulated are added to an accounts list of type List<Account>:

```
var accounts = new List<Account>()
{
    new Account("Christian", 1500),
    new Account("Stephanie", 2200),
    new Account("Angela", 1800)
};
```

code snippet GenericMethods/Program.cs

A traditional way to accumulate all Account objects is by looping through all Account objects with a foreach statement, as shown here. Because the foreach statement uses the IEnumerator interface to iterate the elements of a collection, the argument of the AccumulateSimple() method is of type IEnumerable. The foreach statement works with every object implementing IEnumerable. This way, the AccumulateSimple() method can be used with all collection classes that implement the interface IEnumerable<Account>. In the implementation of this method, the property Balance of the Account object is directly accessed:

```
public static class Algorithm
{
    public static decimal AccumulateSimple(IEnumerable<Account> source)
    {
        decimal sum = 0;
        foreach (Account a in source)
        {
            sum += a.Balance;
        }
        return sum;
    }
}
```

code snippet GenericMethods/Algorithm.cs

The AccumulateSimple() method is invoked this way:

```
decimal amount = Algorithm.AccumulateSimple(accounts);
```

## Generic Methods with Constraints

The problem with the first implementation is that it works only with Account objects. This can be avoided by using a generic method.

The second version of the Accumulate() method accepts any type that implements the interface IAccount. As you've seen earlier with generic classes, generic types can be restricted with the where clause. The same clause is used with generic classes can be used with generic methods. The parameter of the Accumulate() method is changed to IEnumerable<T>. IEnumerable<T> is a generic interface that is implemented by generic collection classes:

```
public static decimal Accumulate<TAccount>(IEnumerable<TAccount> source)
    where TAccount: IAccount
{
    decimal sum = 0;
    foreach (TAccount a in source)
    {
        sum += a.Balance;
    }
    return sum;
}
```

code snippet GenericMethods/Algorithm.cs

The Account class is now re-factored to implement the interface IAccount:

```
public class Account: IAccount
{
    //...
}
```

code snippet GenericMethods/Account.cs

The IAccount interface defines the read-only properties Balance and Name:

```
public interface IAccount
{
    decimal Balance { get; }
    string Name { get; }
}
```

code snippet GenericMethods/IAccount.cs

The new Accumulate() method can be invoked by defining the Account type as generic type parameter:

```
decimal amount = Algorithm.Accumulate<Account>(accounts);
```

code snippet GenericMethods/Program.cs

Because the generic type parameter can be automatically inferred by the compiler from the parameter type of the method, it is valid to invoke the Accumulate() method this way:

```
decimal amount = Algorithm.Accumulate(accounts);
```

## Generic Methods with Delegates

The requirement for the generic types to implement the interface IAccount may be too restrictive. The following example hints at how the Accumulate() method can be changed by passing a generic delegate. Chapter 8 gives you all the details about how to work with generic delegates, and how to use Lambda expressions.

This Accumulate() method uses two generic parameters, T1 and T2. T1 is used for the collection implementing IEnumerable<T1> parameter, which is the first one of the method. The second parameter uses the generic delegate Func<T1, T2, TResult>. Here, the second and third generic parameters are of the same T2 type. A method needs to be passed that has two input parameters (T1 and T2) and a return type of T2:

```
public static T2 Accumulate<T1, T2>(IEnumerable<T1> source,
 Func<T1, T2, T2> action)
{
 T2 sum = default(T2);
 foreach (T1 item in source)
 {
 sum = action(item, sum);
 }
 return sum;
 }
```

code snippet GenericMethods/Algorithm.cs

In calling this method, it is necessary to specify the generic parameter types because the compiler cannot infer it automatically. With the first parameter of the method, the accounts collection that is assigned is of type IEnumerable<Account>. With the second parameter, a Lambda expression is used that defines two parameters of type Account and decimal, and returns a decimal. This Lambda expression gets invoked for every item by the Accumulate() method:

```
decimal amount = Algorithm.Accumulate<Account, decimal>(
 accounts, (item, sum) => sum += item.Balance);
```

code snippet GenericMethods/Program.cs

Don't scratch your head with this syntax yet. The sample code should give you a glimpse about the possible ways to extend the Accumulate() method. Chapter 8 gives you all the details about Lambda expressions.

## Generic Methods Specialization

Generic methods can be overloaded to define specializations for specific types. This is true for methods with generic parameters as well. The Foo() method is defined in two versions. The first accepts a generic parameter; the second one is a specialized version for the int parameter. During compile time, the best match is taken. If an int is passed, then the method with the int parameter is selected. With any other parameter type, the compiler chooses the generic version of the method:

```
public class MethodOverloads
{
    public void Foo<T>(T obj)
    {
        Console.WriteLine("Foo<T>(T obj), obj type: {0}", obj.GetType().Name);
    }

    public void Foo(int x)
    {
        Console.WriteLine("Foo(int x)");
    }

    public void Bar<T>(T obj)
    {
        Foo(obj);
    }
}
```

code snippet Specialization/Program.cs

The Foo() method can now be invoked with any parameter type. The sample code passes an int and a string to the method:

```
static void Main()
{
    var test = new MethodOverloads();
    test.Foo(33);
    test.Foo("abc");
}
```

code snippet GenericMethods/Program.cs

Running the program, you can see by the output that the method with the best match is taken:

Foo(int x)
Foo<T>(T obj), obj type: String

You need to be aware that the method invoked is defined during compile time and not runtime. This can be easily demonstrated by adding a generic Bar() method that invokes the Foo() method, passing the generic parameter value along:

```
public class MethodOverloads
{
    // ...

    public void Bar<T>(T obj)
    {
        Foo(obj);
    }
}
```

The Main() method is now changed to invoke the Bar() method passing an int value:

```
static void Main()
{
    var test = new MethodOverloads();
    test.Bar(44);
}
```

From the output on the console you can see that the generic Foo() method was selected by the Bar() method and not the overload with the int parameter. The reason is that the compiler selects the method that is invoked by the Bar() method during compile time. Because the Bar() method defines a generic
