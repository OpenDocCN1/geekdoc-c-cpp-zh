then in Objective-C it would look like:

```
-(id)initWithString: (NSString *)theString;
```

For a constructor with an extra variable in C# it would look like this:

```
public MyClass(string theString, DateTime theDate)
```

In Objective-C, it would look like:

```
-(id)initWithStringAndDate: (NSString *)theString date: (NSDate *)theDate;
```

# Messages and Methods

To return to the part of Objective-C's syntax that will probably look the most foreign to you, take a look at the square brackets ("[...]").

Because Objective-C is built on top of C, and because dot-notation (which is used in C# for various purposes, including accessing an object's members) is already used by C for accessing the values of a struct, something needed to be done to tell the compiler that you're using an Objective-C object and that you need it to do something.

The square brackets are what distinguish that code. The general format is

```
[variableName messageToSend];
```

When the compiler sees the square brackets, it knows that you're entering Objective-C territory; specifically, that you're sending a message to an object instance.

Before continuing, let's discuss what "message sending" is.

Pragmatically speaking (see "Academic versus Pragmatic Approaches," earlier in this chapter), "sending a message" to an object is basically the same thing as calling a method on a C# object. Yes, the purists will want to point out how different the technical underpinnings are, but for your purposes, it's perfectly fine to say that sending messages is analogous to calling methods.

While reading documentation, books, posts, and so on, you might also run into the term "receiver." Again, pragmatically speaking, you can simply think of the "receiver" as being your object instance.

All together, when discussing Objective-C, if it's written or said that, for example, "You're sending the init message to its receiver," you can read it as, "You're calling the object's init method." If you say it out loud, you'll get kicked out of the Objective-C club, but at least you'll understand in C# terms what's being said.

Now, you also likely noticed that the line contained nested square brackets. In C#, this would be similar to chaining methods together using dot-notation.

To translate, you'd take this snippet of Objective-C:

```
[variableName messageToSend] anotherMessageToSend];
```

and translate it into C# like so:

```
someVariable.SomeMethod().AnotherMethod();
```