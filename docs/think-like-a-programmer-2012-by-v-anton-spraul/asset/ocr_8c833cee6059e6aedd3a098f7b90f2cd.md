ran counter to my usual style, putting the literal on the left forced me to pause momentarily when writing conditional statements. I would think, "I need to remember to put the literal on the left so that I'll catch myself if I use the assignment operator." As you might expect, by having that thought run through my head, I never actually used the assignment operator but always correctly used the equality operator. Now, I no longer put the literal on the left side of the equality operator, but I still pause and let those thoughts run through my head, which keeps me from using the wrong operator.

The lesson here is that being aware of your coding-level weaknesses is often all that is necessary to avoid them. That's the good news. The bad news is that you still have to put in the work to be aware of your coding weaknesses in the first place. The key technique is asking yourself why you made a particular mistake, rather than just fixing the mistake and moving on. This will allow you to identify the general principle you failed to follow. For example, suppose you had written the following function to compute the average of the positive numbers in an array of integers:

```
double averagePositive(int array[ARRAYSIZE]) {
    int total = 0;
    int positiveCount = 0;
    for (int i = 0; i < ARRAYSIZE; i++) {
        if (array[i] > 0) {
            total += array[i];
            positiveCount++;
        }
    }
    return total / (double) positiveCount;
}
```

At a glance, this function looks fine, but upon closer inspection, it has a problem. If there are no positive numbers in the array, then the value of positiveCount will be zero when the loop ends, and this will result in a division by zero at the end of the function 1. Because this is floating-point division, the program may not actually crash but rather produce odd behavior, depending on how the value of this function is used in the overall program.

If you were quickly trying to get your code running and you discovered this problem, you might add some code to handle the case where positiveCount is zero and move on. But if you want to grow as a programmer, you should ask yourself what mistake you made. The specific problem, of course, is that you didn't account for the possibility of dividing by zero. If that's as deep as the analysis goes, though, it won't help you very much in the future. Sure, you might catch another situation where a divisor might turn out to be zero, but that is not a very common situation. Instead, we should ask what general principle has been violated. The answer: that we should always look for special cases that can blow up our code.

By considering this general principle, we'll be more likely to see patterns in our mistakes and therefore more likely to catch those mistakes in the future. Asking ourselves, "Any chance of dividing by zero here?" is not nearly as useful as asking ourselves, "What are the special cases for this data?" By asking the