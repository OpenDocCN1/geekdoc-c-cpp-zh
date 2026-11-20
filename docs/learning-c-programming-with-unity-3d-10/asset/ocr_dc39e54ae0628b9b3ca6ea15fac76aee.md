a moment. To use this in a for loop, we use the following syntax shown in the following code fragment added to the Start() function:

```
//Use this for initialization
void Start ()
{
    int[] primes = {1, 3, 5, 7, 11, 13, 17, 23, 27, 31};
    int items = primes.Length;
    for (int i = 0; i < items; i++)
    {
        print(primes [i]);
    }
}
```

This code prints out a new line for each number stored in the array. Try this out by assigning the script to an object in a new game scene; I usually pick the Main Camera. Each time the for loop iterates, the int i moves to the next item in the array starting with the zeroth index. Once the end of the list is reached, the for loop exits. We could also use a while loop to do the same thing.

```
int j = 0;
while (j < items)
{
    print(primes [j]);
    j++;
}
```

This produces the same output with a few less characters, but the counter j required for the while loop needs to live outside of the while statement's code block. Yet another option, and one that's slightly tailored for an array, is foreach.

# 6.17.2 Foreach: A Reminder

With an array of ints in our primes variable, we can use the following syntax to print out each item in the array:

```
foreach (int i in primes)
{
    print(i);
}
```

This syntax is quite short, simple, and easy to use. The keyword in assigns the int i variable to each element in the primes array as it's given.

Which form you use is up to you, but it's important to know that you have more than one option. Of course, you can use any identifier for counting indexes; int j could just as easily be int index or anything else that makes sense. Though the common convention is to use the for (int i = 0; i < items; i++) form for iterating through an array, the int i variable initialized in the parameter list of the for loop can be used for various things related to the element we're stepping through in the array. We'll be able to use this more often than not when we need to know where we are in the array. If this information isn't necessary, then it's easier to stick to the foreach iterator when using an array.

We can declare arrays of different lengths by using different bits of data. Each one is of a different length. Using the Length property of each array, it's easier for us to print out each array without knowing how many many items are stored in each one.

```
int[] primes = { 1, 3, 5, 7, 11, 13, 17, 23, 27, 31};
int[] fibonacci = {0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144};
int[] powersOfTwo = {1, 2, 4, 8, 16, 32, 64, 128, 255, 512, 1024};
```