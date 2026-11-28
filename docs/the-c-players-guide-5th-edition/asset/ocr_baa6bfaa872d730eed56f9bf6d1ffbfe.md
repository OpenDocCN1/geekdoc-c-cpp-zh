A variable solves this problem for us. Variables are named locations where data is stored in memory. Each variable has three parts: its name, type, and contents or value. A variable's type is important because it lets us know how many bytes to reserve for it in memory, and it also allows the compiler to ensure that we are using its contents correctly.

![](bbox=[0.82, 0.07, 0.93, 0.18])

The first step in using a variable is to declare it. Declaring a variable allows the computer to reserve a spot for it in memory of the appropriate size.

After declaring a variable, you can assign values or contents to the variable. The first time you assign a value to a variable is called initializing it. Before a variable is initialized, it is impossible to know what bits or bytes might be in that memory location, so initialization ensures we only work with legitimate data.

While you can only declare a variable once, you can assign it different values over time as the program runs. A variable for the player's score can update as they collect points. The underlying memory location remains the same, but the contents change with new values over time.

The third thing you can do with a variable is retrieve its current value. The purpose of saving the data was to come back to it later. As long as a variable has been initialized, we can retrieve its current contents whenever we need it.

# CREATING AND USING VARIABLES IN C#

The following code shows all three primary variable-related activities:

```
```csharp
string username;
username = Console.ReadLine();
Console.WriteLine("Hi " + username);
```
```

A variable is declared by listing its type and its name together (string username).

A variable is assigned a value by placing the variable name on the left side of an equal sign and the new value on the right side. This new value may be an expression that the computer will evaluate to determine the value (username = Console.ReadLine()).

Retrieving the variable's current value is done by simply using the variable's name in an expression ("Hi " + username). In this case, your program will start by retrieving the current value in username. It then uses that value to produce the complete "Hi [name]" message. The combined message is what is supplied to the WriteLine method.

You can declare a variable anywhere within your code. Still, because variables must be declared before they are used, variable declarations tend to gravitate toward the top of the code.

Each variable can only be declared once, though your programs can create many variables. You can assign new values to variables or retrieve the current value in a variable as often as you want:

```
```csharp
string username;
username = Console.ReadLine();
Console.WriteLine("Hi " + username);
```
```