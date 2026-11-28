```
// Create a Random object.
Random rand = new Random();
```

```
// Get a random integer and assign it to number.
// number = rand.Next();
```

After this code executes, the `number` variable contains a random integer. If you call the `Next` method with no arguments, as shown in this example, the returned integer is somewhere between 0 and 2,147,483,647. Alternatively, you can pass an argument that specifies an upper limit to the generated number's range. In the following statement, the value assigned to `number` is somewhere between 0 and 99:

```
number = rand.Next(100);
```

The random integer's range does not have to begin at zero. You can add or subtract a value to shift the numeric range upward or downward. In the following statement, we call the `Next` method to get a random number in the range of 0 through 9, and then we add 1 to it. So, the number assigned to `number` is somewhere in the range of 1 through 10:

```
number = rand.Next(10) + 1;
```

The following statement shows another example. It assigns a random integer to `number` between -50 and +49:

```
number = rand.Next(100) - 50
```

# The NextDouble Method

You can call a Random object's `NextDouble` method to get a random floating-point number between 0.0 and 1.0 (not including 1.0). The following code shows an example:

```
// Declare a Double variable.
double number;
```

```
// Create a Random object.
Random rand = new Random();
```

```
// Get a random number and assign it to number.
// number = rand.NextDouble();
```

After this code executes, the `number` variable will contain a random floating-point number in the range of 0.0 up to (but not including) 1.0.

In Tutorial 5-8, you will use random numbers to determine whether the heads or tails side of a coin is facing up after the coin has been tossed.

VideoNote
Tutorial 5-8:
Simulating
Coin Tosses

# Tutorial 5-8:
Simulating Coin Tosses

In this tutorial, you create an application that simulates the tossing of a coin. Each time the user tosses the coin, the application uses a `Random` object to get a random integer in the range of 0 through 1. If the random number is 0, it means the tails side of the coin is up, and if the random number is 1, it means the heads side is up. The application displays an image of a coin showing either heads or tails, depending on the value of the random number.

+   Step 1: Start Visual Studio and begin a new Windows Forms Application project named `Coin Toss`.