
### 12.7 Nested Loops

Much like if statements, loops can be nested within each other. Just remember to practice good formatting habits to keep the code from being too confusing. Take a look at the example below, then let's talk our way through it.

```cpp
// a single day
for(int hours = 0; hours < 24; hours++)
{
    // a single hour
    for(int minutes = 0; minutes < 60; minutes++)
    {
        // a single minute
        for(int seconds = 0; seconds < 60; seconds++)
        {
            //outputs the current time
            cout << hours << ':' << minutes
            << ':' << seconds << endl;
        }
    }
}
```

For those readers who concluded that this is a clock simulation, you are correct! Our system of time is set up that we have 24 hours in a day, and each hour is a 60 minute cycle, and each minute is a 60 second cycle. The code mimics this by advancing the seconds 60 times before advancing each minute. After 60 minutes, the hour counter loop is incremented. Each time an outer loop starts another iteration, variables inside the inner loops are reset.

### 12.8 Infinite Loops

Remember to have some way of advancing towards the end condition. What will happen if you can't reach that end condition from within the loop? Most likely an infinite loop will occur, which is a loop that can't stop itself. Depending on the operation of the loop, you may not know what is happening, and the loop could potentially cause disastrous results. Let's look at an example of a while loop that suffers from an infinite loop.

```cpp
int counter = 1;
while(counter != 12)
{
    cout << counter << endl;
    counter += 2;
}
```

Because counter starts with a value of 1, and adds 2 each time the loop executes, counter will always be odd, and never equal twelve. Therefore, the loop will never end.

### 12.9 Review Questions

- 1. Create a while loop that increments some integer variable x initialized with a value of 0 by 3 until the value of x reaches a value of 30. Make sure you declare the variable and initialize it first!

- 2. Create a do-while loop that reads integer values given by the user into an integer variable x, initialized to 0, then adds those values onto some variable named totalVal until totalVal reaches at least 20.

- 3. Create a for loop that outputs your name to the screen 10 times before exiting the loop.

- 4. Spot the logic error and correct it in the following code:

```cpp
for(int j = 10; j > 0; j--)
{
    cout << j << endl;
    if (j = 1)
    {
        cout << "BOOM!\n";
    }
}
```

- 5. In the last question, was the loop an event-controlled loop or count-controlled loop?

### 12.10 Review Answers

- 1.

```cpp
int x = 0;
while (x < 30)
{
    x += 3;
}
```

- 2.

```cpp
int x = 0;
int totalVal = 0;
do
{
    cout << "Type in a number: ";
    cin >> x;
    totalVal += x;
}
while (totalVal < 20);
```

- 3.

```cpp
for (int i = 0; i < 10; i++)
{
    cout << "Your name here\n";
}
```

- 4.

```cpp
for (int j = 10; j > 0; j--)
{
    cout << j << endl;
    if (j == 1)
    {
        cout << "BOOM!\n";
    }
}
```

- 5. Count-controlled

### 12.11 Further Reading

- http://www.cplusplus.com/doc/tutorial/control/
- http://www.cprogramming.com/tutorial/lesson3.html
- http://www.cprogramming.com/c++11/c++11-ranged-for-loop.html

## Chapter 13: Arrays

An array is a series of variables that are of the same type (`int`, `float`, `double`, `char`, and so on). Arrays are held in a computer's memory in a strict linear sequence. An array does not hold anything other than the elements of the specified type, so there is no assigning an array of type `float` and hoping to store a `string` there. Doing so would cause a "type mismatch error" and the program wouldn't compile. To create an array, the programmer types something like this:

```cpp
char Scott[5];
```

The `char` is the data type for all elements in the array. `Scott` is the name of the array (you can be as creative as you want with the name), and the 5 inside the square brackets represents the size of the array. So `char Scott[5]` can hold 5 pieces of data that are of type `char`.

When trying to visualize an array, think of a rectangle split up into as many pieces as the array has places to hold data. In Figure 13.1, the rectangle has five spaces, each of type `char` awaiting some values.

In order to refer to the individual elements in an array, we start with the number 0 and count upwards. We use `[0]` to access the first element in the array, `[1]` for the second, `[2]` for the third, and so on. In order to read or write certain locations of the array, we state the name of the array and the element we want to access. It should look like this:

```cpp
Scott[3] = 'Q';
cout << Scott[3];
```

The diagram below depicts how the computer interprets this.

![](img/2ce6f85dcc7178c5bc64eefc344b248b_87_0.png)

Figure 13.1: The array named Scott has five spaces for char data

![](img/2ce6f85dcc7178c5bc64eefc344b248b_87_1.png)

Figure 13.2: The fourth element of Scott now contains 'Q'

You can also store values inside the array ahead of time when you declare the array. To do so, you need to enclose the values of the appropriate type in brackets and separate the values with a comma. Below are two examples, one an array where each element is of type char and another where each element is of type int.

```cpp
char Scott[5] = { 'S', 'c', 'o', 't', 't' };
int John[5] = {99, 5, 1, 22, 7};
```

Note that, in the C and C++ language, arrays of characters intended to be treated as a string must contain a special character called the null character¹ or null terminator. The null terminator marks the end of the string. In C++, this is represented by the special character '\0'. Because the null terminator takes up one element in the array, any character that is intended to be used as a printable string must be declared having a size one larger than the longest string that you expect to store. Initializing the above character array should really be done as the following (notice that we make the array one element larger):

```cpp
char Scott[6] = { 'S', 'c', 'o', 't', 't', '\0' };
```

Alternatively, you can initialize a character array with a string literal, as below. We discuss string literals in more detail in Chapter 3.

```cpp
char Scott[6] = "Scott";
```

It is also possible to let the computer figure out the appropriate length for an array when the array is being initialized at the same time as when it is declared. The below code produces an identical array as the previous example:

```cpp
char Scott[] = "Scott";
```

¹Often abbreviated NUL; Note that this is not the same as the NULL pointer

### 13.1 Multi-dimensional Arrays

A two-dimensional array (some might call it a "matrix") is the same thing as an array, but is an "array of arrays". Here's a two-dimensional three-by-three array:

```cpp
int Rich [3][3]; // 2D
```

Declaring arrays with more dimensions are possible with similar syntax. Here's a three-dimensional 10 x 10 x 10 example:

```cpp
int Sam [10][10][10]; // 3D
```

And here is a four-dimensional 10 x 10 x 10 x 10 array. This is possible even though it's hard to visualize.

```cpp
int Travis [10][10][10][10]; // 4D
```

A user can input values into a multi-dimensional array in a similar way as a single-dimensional array described in Chapter 19.

```cpp
int neo[3][3] = {{1,2,3}, {4,5,6}, {7,8,9}};
cout << neo[0][0] << endl << endl; // first number, 1
cout << neo[2][2]; // last number, 9
```

The same logic is applied for 3-dimensional and 4-dimensional arrays, but when filling them be mindful of the order of the input so that when you want to view certain elements in the array you are able to correctly access them.

### 13.2 Review Questions

- 1. Declare an integer array named myInt with a size of 10.
- 2. If an array has a size of 20, how many indexes are there in the array and what are they?
- 3. Declare a character array named myArray with a size of 4, and initialize the characters in the array to 'Z', 'a', 'c', and 'h'.
- 4. Create a program in which an integer array named myArray is declared with a size of 10. Use a for loop to prompt the user to store a value in every index of the array. After the array is given values, output the values of the array to the screen using a for loop. Output each value of the array on its own line.

### 13.3 Review Answers

- 1. `int myInt[10];`
- 2. There are 20: indexes 0 through 19.
- 3. `char myArray[4] = {'Z', 'a', 'c', 'h'};`
