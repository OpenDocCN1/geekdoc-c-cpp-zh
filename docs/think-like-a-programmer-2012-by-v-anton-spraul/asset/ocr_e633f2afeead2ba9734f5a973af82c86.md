With the function in place, we can modify the basic “find the largest number” again to find the agent with the highest monthly sales average:

```
int highestAverage = ●arrayAverage(sales[0], 12);
for (int agent = 1; agent < NUM_AGENTS; agent++) {
    int agentAverage = ●arrayAverage(sales[agent], 12);
    if (agentAverage > highestAverage)
        highestAverage = agentAverage;
}
cout << "Highest monthly average: " << highestAverage << "\n";
```

The big new idea here is shown in the two calls to arrayAverage. The first parameter accepted by this function is a one-dimensional array of int. In the first call, we pass sales[0] for the first argument ●, and in the second call, we pass sales[agent] ●. So in both cases, we specify a subscript for the first dimension of our two-dimensional array sales, but not for the second dimension. Because of the direct relationship between arrays and addresses in C++, this reference indicates the address of the first element of the specified row, which can then be used by our function as the base address of a one-dimensional array consisting of just that row.

If that sounds confusing, look again at the declaration of the sales array, and in particular, the initializer. The values are laid out in the initializer in the same order they will be laid out in memory when the program is executing. So sales[0][0], which is 1856, will come first, followed by sales[0][1], 498, and so on through the last month for the first agent, sales[0][11], 32. Then the values for the second agent will begin, starting with sales[1][0], 5865. Therefore, even though the array is conceptually 3 rows of 12 values, it’s laid out in memory as one big sequence of 36 values.

It’s important to note that this technique works because of the order we’ve placed the data into the array. If the array were organized along the other axis, that is, by month instead of by agent, we couldn’t do what we are doing here. The good news is that there is an easy way to make sure you have set up the array appropriately—just check the initializer. If the data you want to individually process isn’t contiguous in the array initializer, you’ve organized the data the wrong way.

The last thing to note about this code is the use of the temporary variable, agentAverage. Because the average monthly sales for the current agent is potentially referenced twice, once in the conditional expression of the if statement and then again in the assignment statement in the body, the temporary variable eliminates the possibility of calling arrayAverage twice for the same agent’s data.

This technique of considering a multidimensional array as an array of arrays directly from our core principle of breaking problems up into simpler components and in general makes multidimensional array problems a lot easier to conceptualize. Even so, you may be thinking that the technique looks a little tricky to employ, and if you’re like most new C++ programmers, you are probably a little wary of addresses and behind-the-scenes address