# 4.5 bool Variables and Flags

CONCEPT: You can store the values true and false in bool variables, which are commonly used as flags.

The C# language provides the bool data type that you can use to create variables that hold true or false values. Here is an example of the declaration of a bool variable:

```
```csharp
bool grandMaster;
```
```

This declares a bool variable named grandMaster. In the program we can assign the values true or false to the variable, as shown here:

```
```csharp
if (points > 5000)
{
    grandMaster = true;
}
else
{
    grandMaster = false;
}
```
```

Variables of the bool data type are commonly used as flags. A flag is a variable that signals when some condition exists in the program. When the flag variable is set to false, it indicates that the condition does not yet exist. When the flag variable is set to true, it means the condition does exist. For example, the previous code might be used in a game to determine whether the user is a “grand master.” If he or she has earned more than 5,000 points, we set the grandMaster variable to true. Otherwise, we set the variable to false. Later in the program we can test the grandMaster variable, like this:

```
```csharp
if (grandMaster)
{
    powerLevel += 500;
}
```
```

This code performs the following: if grandMaster is true, add 500 to powerLevel. Here is another example:

```
```csharp
if (!grandMaster)
{
    powerLevel = 100;
}
```
```

This code performs the following: if grandMaster is not true, set powerLevel to 100.

# Checkpoint

4.18 What special values can you store in a bool variable?
4.19 What is a flag variable?

# 4.6 Comparing Strings

CONCEPT: You can use certain relational operators and methods to compare strings.