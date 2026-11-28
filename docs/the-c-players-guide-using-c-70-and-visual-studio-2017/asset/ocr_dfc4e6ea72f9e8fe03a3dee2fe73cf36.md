Inside of the loop, you can use the score variable. One key thing to note is that inside of the loop, you have no way of knowing what index you are currently at. (You don't know if you are on scores[2] or scores[4].) In many cases, that's no big deal. You don't care what index you're at, you just want to do something with each item in the array.

If you need to know what index you're at, your best bet is to use a for loop instead:

```
int[] scores = new int[10];
for(int index = 0; index < scores.Length; index++)
{
    int score = scores[index];
    Console.WriteLine("Score #" + index + ": " + score);
}
```

Compared to a for loop, a foreach loop has a tendency to be more readable. There is not as much overhead clutter inside the parentheses. Also, in many cases the first thing you do a for loop is use the index to get the correct item out of the array. This is bypassed with a foreach loop.

But foreach loops are somewhat slower, simply as a result of their internal mechanics. If you're discovering that a particular foreach loop is taking way more time than you'd like, converting it to a for loop is an easy way to get a little extra speed out of it.

This leaves us with a final question: when can foreach loops be used? The short answer (which won't make much sense just yet) is that it can be used on anything that implements the IEnumerable interface. We haven't talked about interfaces at all yet, but virtually every container or collection across the .NET Platform uses it. That means that foreach can be used on almost anything that has multiple items in it.

**Try It Out!**

**Minimum and Averaging Revisited.** Earlier in this chapter, I presented code to go through an array and find the minimum value contained in it. I also presented code to average the values in an array. Using that code as a starting point, rewrite them to use foreach loops instead.