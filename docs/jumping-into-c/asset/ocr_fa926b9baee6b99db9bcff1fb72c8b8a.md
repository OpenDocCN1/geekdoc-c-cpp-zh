+   1) Go over all numbers from 1 to 100
+   2) For each number, test if it is prime
+   3) If the number is prime, print it

Ok, that's great, we've divided this into a few different, smaller problems—but clearly we can't translate this into a program yet. What do we need to do? Can you think of a way to go through the numbers from 1 to 100? That sounds an awful lot like a loop. In fact, we can practically write the code for that already:

```
for ( int i = 0; i < 100; i++ )
{
    // check if i is prime? If it is, print it
}
```

Let's put in a little bit of a placeholder function—call it isPrime. This function should return true if its argument is prime, or false otherwise. We'll need to figure out how to implement isPrime, but if we imagine it exists, we can at least fill in a little more code. Most functions we can imagine, we can write, and we've made the problem a little bit smaller—checking one number for primality is a smaller problem than checking 100—so we're on track.

```
for ( int i = 0; i < 100; i++ )
{
    if ( isPrime( i ) )
    {
        cout << i << endl;
    }
}
```

Isn't that nice? We have a basic structure to work with. Now all we need to do is write isPrime. Let's think about how to check if a number is prime or not. A number is prime if it has no divisors other than 1 and itself. Does that definition give us enough information to break this down into smaller sub-problems? I think it does. To check if a number has a divisor, we need to see if there's any number (other than 1 and itself) that divides it evenly. Since we need to check division by multiple different numbers, that suggests we need another loop. Here are the specific steps for this part of the algorithm:

+   1) For each between 1 to the number being tested
+   2) Check if the number is divisible by the loop variable
+   a. If it is, return false
+   3) If it's not divisible by any of these values, return true

Let's see if we can translate this into some source code. We don't yet know how to check if a number is divisible by another number of not—let's take a leap of faith and assume we can figure that out, and for now we'll just use a function, isDivisible, as a placeholder for that logic.

```
bool isPrime ( int num )
{
    for ( int i = 2; i < num; i++ )
    {
        if ( isDivisible( num, i ) )
```