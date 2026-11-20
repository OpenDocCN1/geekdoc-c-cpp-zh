This code prints out a new line for each number stored in the array. Each time the for loop iterates, the int i moves to the next item in the array starting with the zeroth index. Once the end of the list is reached, the for loop exits. We could also use a while loop to do the same thing.

```
int j = 0;
while (j < primesLength)
{
    Debug.Log(primes[j++]);
}
```

This produces the same output with the brevity of the while syntax, but the counter j required for the while loop needs to live outside of the while statement's code block. Something to consider for why we'd store the Length property as performance.

Consider the Length property of an array needs to be looked up may take several nano seconds. Each iteration of a for loop and a while loop would need ask the array for the Length property. By storing an arrayLength by request the Length property once you've shaved off a few nano seconds of compute time.

```
/*
 *
 *      Length needs to be
 *      requested every loop
 *
 */
for (int i = 0; i < primes.Length; i++)
{
    Debug.Log(primes[i]);
}
```

Yet another option, and one that's slightly tailored for an array, is foreach.

# 6.17.2 Foreach: A Reminder

With an array of ints in our primes variable, we can use the following syntax to print out each item in the array:

```
int[] primes = new int[] { 1, 3, 5, 7, 11, 13, 17, 23, 27, 31 };
foreach (int p in primes)
{
    Debug.Log(p);
}
```

This syntax is quite short, simple, and easy to use. The keyword in assigns the int p variable to each element in the primes array it's given. Using a foreach loop we lose a counter to keep track of the number of iterations we've looped through the statement.

Which form you use is up to you, but it's important to know that you have more than one option. Of course, you can use any identifier for counting indexes; int j could just as easily be int i or anything else that makes sense. Though the counting convention is to use the for (int i = 0; i < items; i++) form for iterating through an array, the int i variable initialized in the parameter list of the for loop can be used for various things related to the element we're stepping through in the array. We often need to know where we are in the array. If this information isn't necessary, then it's easier to stick to the foreach iterator when using an array.

We can declare arrays of different lengths by using different bits of data. Each one is of a different length. Using the Length property of each array, it's easier for us to print out each array without knowing how many items are stored in each one.