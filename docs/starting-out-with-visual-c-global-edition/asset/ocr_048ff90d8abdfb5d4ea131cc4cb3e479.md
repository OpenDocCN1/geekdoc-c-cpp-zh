# Creating a Class

You create a class by writing a class declaration. This is the general format of a class declaration:

```
class ClassName
{
    Member declarations go here...
}
}
```

The first line of a class declaration is known as the class header. It starts with the word class, followed by the name of the class. The same rules for naming variables apply to naming classes. Most programmers follow the convention of beginning class names with an uppercase letter. This helps to easily distinguish class names from variable names when reading code.

Following the class header is an opening curly brace. Next, you write the class's member declarations. These are the statements that define the class's fields, properties, and methods. A closing curly brace appears at the end of the class declaration.

Let's look at a simple example. Suppose we are writing a program to simulate the tossing of a coin. In the program, we need to repeatedly toss a coin and each time determine whether it landed heads up or tails up. First, we write a class named Coin that can perform the behaviors of the coin. The following code sample shows the Coin class. (Note that this class is only part of the application's code. In a moment, you will see where it should appear in the project, but for now, we concentrate only on this class.)

```
1 class Coin
2 {
3     // Field to represent the side facing up;
4     private string sideUp;
5
6     // Constructor
7     public Coin()
8     {
9         sideUp = "Heads";
10     }
11
12     // The toss method simulates tossing the coin.
13     public void Toss()
14     {
15         // Create a Random object.
16         Random rand = new Random();
17
18         // Use a random number to determine
19         // the side of the coin is facing up.
20         // 0 = Heads, 1 = Tails
21         if (rand.Next(2) == 0)
22         {
23             sideUp = "Heads";
24         }
25         else
26         {
27             sideUp = "Tails";
28         }
29     }
30
31     // The GetSideUp method returns the value
32     // of the sideUp field.
33     public string GetSideUp()
34     {
```