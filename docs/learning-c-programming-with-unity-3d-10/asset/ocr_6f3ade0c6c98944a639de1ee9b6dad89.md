![](bbox=[0.22, 0.09, 0.78, 0.5])

Using the same variable named MyVariable and after assigning it different values, we get different numbers printed to the Console panel. This is because the identifier MyVariable is nothing more than its value; it's just a number. In other words we could use the following code fragment and get the same result from both print outputs.

```
```csharp
int MyVariable = 7;
print (MyVariable + MyVariable); //prints 14
print (7 + 7); //prints 14
```
```

If we want to mix variables together we can do that too. Because MyVariable is an integer value, we can treat it like any other integer, or whole number. This can be demonstrated best with another int variable.

```
```csharp
int MyVariable = 7;
int MyOtherVariable = 3;
print (MyVariable * MyOtherVariable); //prints 21
print (MyVariable * 3); //prints 21
```
```

Here we'll get an expected 21 printed out to the Console panel from both of the print functions. To be clear, MyVariable * MyOtherVariable and MyVariable * 3 are equivalent; next, let's consider what happens when we assign a variable to another variable:

```
```csharp
int MyVariable = 7;
int MyOtherVariable = 3;
print (MyVariable * MyOtherVariable); //prints 21
MyVariable = MyOtherVariable; //what's happening here?
print (MyVariable * MyOtherVariable);
```
```

Now we have MyVariable being assigned the value that is MyOtherVariable. Therefore, let's think through this logic. MyOtherVariable is assigned a value of 3, so if we assign MyVariable a