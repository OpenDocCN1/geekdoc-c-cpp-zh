The string type is used to store text of any length. The name “string” comes from the field of formal languages, where a string is defined as a sequence of symbols chosen from a set of specific symbols. In our case, that set of symbols is the set of all Unicode characters, which we discussed with the char type.

To create or assign values to string type variables, you follow the same pattern as all of the other types we’ve seen. String literals are marked with double quotes:

```
```csharp
string message = "Hello World!";
message = "Purple Monkey Dishwasher";
```
```

When you see this, you’ll probably think back to the Hello World program we made, because we saw a very similar thing there. It turns out, when we used the line Console.WriteLine("Hello World!"); we were using a string there as well!

> **Try It Out!**
> **Variables Everywhere.** Create a new console application and in the Main method, create one variable of every type we’ve discussed here. That’s 13 different variables. Assign each of them a value. Print out the value of each variable.

In this section, we’ve covered a lot of types, and I know it can be a bit overwhelming. Don’t worry too much. This chapter will always be here as a reference for you to come back to later.

There are a lot more to types than we’ve discussed here (beyond the built-in types) but this has given us a good starting point. As we continue to learn C#, we’ll learn even more about the C# type system. The following diagram shows all of the types we’ve discussed so far. You can see that we’re still missing a few pieces, but we’ll pick those up as we go.

![](bbox=[0.209, 0.513, 0.855, 0.907])