
This code allows us to use any string in the input field, which results in an error. Without the try{}-catch(){} keywords, we'd have an Update () that looks more like the following.

```csharp
void Update ()
{
    int i;
    i = int.Parse(input);
    Debug.Log("i = " + i);
}
```

As soon as any other character is used in the string field, we'd get a bunch of errors in the Console panel.

```
FormatException: Input string was not in the correct format
System.Int32.Parse (System.String s) (at Applications/buildAgent/work/
b59ae78cff80e584/mcs/class/corlib/System/Int32.cs:629)
Warnings.Update () (at Assets/Warnings.cs:15)
```

The try{} statement makes an attempt to do some process to the input with i = int.Parse(input). Should this fail, the catch{} statement picks up that failure and makes a correction. If the try{} succeeds, then the catch{} isn't called. We can make additional changes to the try{} statement even if the initial parse works out.

We can give ourselves more information about what is going wrong with some parameters going into the catch{}. To start we'll want to add a new directive at the beginning of the class.

```csharp
using UnityEngine;
using System.Collections;
using System;
```

The addition of using System to the directives will open up the Exception type to our catch() call.

```csharp
catch (Exception e)
{
    Debug.LogWarning(e);
    i = 0;
}
```

When any invalid inputs are made, we get the following warning:

```
System.FormatException: Input string was not in the correct format
```

This means that we know not only that try{} failed, but why it failed. We can create a specific response to the failure. When the failure occurs for different reasons, we can create different catches for each situation.

## 7.12.2 Exception Messages

One of the overrides of the Exception class is a message. We can use the message to tell us what situation created the Exception and what we can do about it.

```csharp
int CheckInput(string s)
{
    int parsed = 0;
    if(string.IsNullOrEmpty(s))
        throw new Exception("null");
    }
    parsed = int.Parse(s);
    return parsed;
}
```

Let's start with a new function that can check for different types of input problems. With the above code, we're starting with a parsed int that will be assigned the incoming string. An if statement checks if the string coming in is null; if that's the case, then we use the throw keyword and create a new Exception(); with "null" as its parameter. In the Update () function, we'll add in the code to the try{} statement.

```csharp
void Update ()
{
    int i;
    //give parsing a string a shot
    try
    {
        i = CheckInput(input);
    }
    catch (Exception e)
    {
        Debug.LogWarning(e);
        i = 1;
    }
    Debug.Log("i = " + i);
}
```

The catch() statements that follow the CheckInput() function will catch the Exception() created before it. This might seem a bit arbitrary, but it's an interesting feature of C#. Here we're seeing a new Exception() object being created, and a catch() statement is getting it without directly telling it to do so. Indeed there's a great deal of underlying architecture that allows for this.

When the above code is run and the Inspector panel has nothing entered in the Input panel, we get the following warning issued to the Console panel in Unity 3D.

```
System.Exception : null
```

Here, null is the string we entered into the Exception when we created it. Because we were able to catch this problem and make decision on how to handle it, we saved the game from an execution error. There are, however, already predefined exceptions that were written for situations where null is a problem.

```csharp
int CheckInput(string s)
{
    int parsed = 0;
    if(string.IsNullOrEmpty(s))
    {
        throw new ArgumentNullException("please enter something");
        //different exception thrown!
    }
    parsed = int.Parse(s);
    return parsed;
}
```

We can catch this specific exception with a catch that is looking for this to be thrown. This becomes more important once we start looking at situations where we require some number to be entered before we can continue.

```csharp
void Update ()
{
    int i = 0;
    //give parsing a string a shot
    try
    {
        i = CheckInput(input);
    }
catch (ArgumentNullException e)
{
    //just catches a null arg
    Debug.LogWarning("null arg! " + e);
    i = 2;
}
catch (Exception e)
{
    //catches any other Exception
    Debug.LogWarning("catch all " + e);
    i = 1;
}
Debug.Log("i = " + i);
}
```

In the Update (), we can add another catch to look for null argument exceptions to be thrown. The above code will set int i to 2, should there be no argument in the input field. It's only set up for that one type of exception. The second catch will throw an Exception for any other unexpected condition.

```csharp
int CheckInput(string s)
{
    int parsed = 0;
    if(string.IsNullOrEmpty(s))
    {
        throw new ArgumentNullException("please enter something");
    }
    parsed = int.Parse(s);
    if(parsed > 100)
    {
        throw new NotImplementedException();
    }
    return parsed;
}
```

Here we can throw another exception if the parsed value is greater than 100. Throwing a NotImplementedException() is more useful for development. However, if we don't make a catch specific for this, the catch (Exception e) will grab it since Exception is the base class for all other exceptions. Using any number greater than 100 will throw the following message:

> catch all System.NotImplementedException: The requested feature is not implemented.

The situations where this is required mostly come into play when dealing with player input. For instance, an age field can check for anything other than numbers, throw an exception and have a catch, change a value to something reasonable, and display a message.

The try-catch system operates more gracefully than a long if statement ladder. We could use a switch for every situation or even several goto statements to deal with different problems. However, the try-catch method was specifically designed for dealing with a variety of problems. It's best to use the tools for what they were intended for.

When situations arise that have not been anticipated by a system exception, we're going to need to write our own exception.

## 7.12.3 Custom Exceptions

Working with many different conditions complicates debugging. Finding and dealing with a specific error condition is best dealt with by using custom exception code.

```csharp
public class MyException : Exception
{
    public MyException()
    {
    }
    public MyException(string message) : base(message)
    {
    }
    public MyException(string message, Exception innerException)
        : base(message,innerException)
    {
    }
}
```

We start a new exception with the above class. It's important that we implement all the methods that were implemented in the base Exception class. However, with this we've added no additional information to the base Exception class we're extending. Since we've been dealing with an int, we'll want to add relevant information to our MyException() class.

```csharp
public class MyException : Exception
{
    public int Number;//relevant information
    public MyException()
    {
    }
}
```

The above fragment includes a new Number variable to which we can implement some use. Of course, this means that to throw our exception, we need to change how it's thrown.

```csharp
int CheckInput(string s)
{
    int parsed = 0;
    if(string.IsNullOrEmpty(s))
    {
        MyException e = new MyException("null");
        e.Number = 0;
        throw e;
    }
    parsed = int.Parse(s);
    if(parsed > 100)
    {
        MyException e = new MyException("too high");
        e.Number = parsed;
        throw e;
    }
    return parsed;
}
```

We can rewrite the CheckInput() function to throw our new MyException at a catch{} statement following the try{} statement. With something more specific for our use, we can begin to make better use of the catch{} statement.

```csharp
void Update ()
{
    int i = 0;
    //give parsing a string a shot
}
```
