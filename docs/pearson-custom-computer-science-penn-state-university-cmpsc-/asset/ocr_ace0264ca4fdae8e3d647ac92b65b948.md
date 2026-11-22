```
int main()
{
    // Constants
    const int MIN_VALUE = 1; // Minimum die value
    const int MAX_VALUE = 6; // Maximum die value
    // Variables
    int die1; // To hold the value of die #1
    int die2; // To hold the value of die #2
    // Get the system time.
    unsigned seed = time(0);
    // Seed the random number generator.
    srand(seed);
    cout << "Rolling the dice.\n";
    die1 = (rand() % (MAX_VALUE - MIN_VALUE + 1)) + MIN_VALUE;
    die2 = (rand() % (MAX_VALUE - MIN_VALUE + 1)) + MIN_VALUE;
    cout << die1 << endl;
    cout << die2 << endl;
    return 0;
}
```

# Program Output

Rolling the dice...
5
2

# Program Output

Rolling the dice...
4
6

# Program Output

Rolling the dice...
3
1

# Checkpoint

+   20 Write a short description of each of the following functions:
+   cos log sin
+   exp log10 sqrt
+   fmod pow tan
+   
+   21 Assume the variables angle1 and angle2 hold angles stored in radians. Write a statement that adds the sine of angle1 to the cosine of angle2 and stores the result in the variable x.
+   
+   22 To find the cube root (the third root) of a number, raise it to the power of 1/3. To find the fourth root of a number, raise it to the power of 1/4. Write a statement that will find the fifth root of the variable x and store the result in the variable y.