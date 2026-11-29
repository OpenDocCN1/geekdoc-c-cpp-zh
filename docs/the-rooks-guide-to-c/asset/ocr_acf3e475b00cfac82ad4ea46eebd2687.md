# ## 12.7 Nested Loops

Much like if statements, loops can be nested within each other. Just remember to practice good formatting habits to keep the code from being too confusing. Take a look at the example below, then let's talk our way through it.

```
```cpp
// a single day
for(int hours = 0; hours < 24; hours++)
{
    // a single hour
    for(int minutes = 0; i < 60; minutes++)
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
```

For those readers who concluded that this is a clock simulation, you are correct! Our system of time is set up that we have 24 hours in a day, and each hour is a 60 minute cycle, and each minute is a 60 second cycle. The code mimics this by advancing the seconds 60 times before advancing each minute. After 60 minutes, the hour counter loop is incremented. Each time an outer loop starts another iteration, variables inside the inner loops are reset.

# ## 12.8 Infinite Loops

Remember to have some way of advancing towards the end condition. What will happen if you can't reach that end condition from within the loop? Most likely an infinite loop will occur, which is a loop that can't stop itself. Depending on the operation of the loop, you may not know what is happening, and the loop could potentially cause disastrous results. Let's look at an example of a while loop that suffers from an infinite loop.