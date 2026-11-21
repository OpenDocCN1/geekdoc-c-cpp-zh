```
if(itemOrdered >= 101 && itemOrdered <= 110)
isValidItem = true;
```

If the valid item numbers are nonsequential, however—for example, 101, 108, 201, 213, 266, 304, and so on—you must code the following deeply nested if statement or a lengthy OR comparison to determine the validity of an item number:

```
if(itemOrdered == 101)
isValidItem = true;
else if(itemOrdered == 108)
isValidItem = true;
else if(itemOrdered == 201)
isValidItem = true;
// and so on
```

![](bbox=[0.72, 0.29, 0.78, 0.35])

You might prefer to declare the validValues array as a constant array because, presumably, the valid item numbers should not change during program execution. In C#, you must use the keywords static and readonly prior to the constant declaration. To keep these examples simple, all arrays in this chapter are declared as variable arrays.

# ## Using a for Loop to Search an Array

Instead of creating a long series of if statements, a more elegant solution is to compare the itemOrdered variable to a list of values in an array. You can initialize the array with the valid values by using the following statement:

```
int[] validValues = {101, 108, 201, 213, 266, 304, 311,
409, 411, 412};
```

Next, you can use a for statement to loop through the array and set a Boolean variable to true when a match is found:

```
for(int x = 0; x < validValues.Length; ++x)
if(itemOrdered == validValues[x])
isValidItem = true;
```

![](bbox=[0.72, 0.62, 0.78, 0.68])

In place of the for loop, you could use a foreach loop. You also could use a while loop, but for and foreach loops are used more commonly with arrays.

This simple for loop replaces the long series of if statements. What’s more, if a company carries 1000 items instead of ten, then the list of valid items in the array must be altered, but the for statement does not change at all. As an added bonus, if you set up another array as a parallel array with the same number of elements and corresponding data, you can use the same subscript to access additional information. For example, if the ten items your company carries have ten different prices, then you can set up an array to hold those prices as follows:

```
double[] prices = {0.89, 1.23, 3.50, 0.69...};
// and so on
```

![](bbox=[0.72, 0.81, 0.78, 0.87])

This type of search is called a sequential search because each array element is examined in sequence.

The prices must appear in the same order as their corresponding item numbers in the validValues array. Now the same for loop that finds the valid item number also finds the price, as shown in the program in Figure 6-4. In other words, if the item number is found in the second position in the validValues array, then you can find the correct price in the second position in the prices array. In the program in Figure 6-4, the variable used as a subscript, x, is set to 0 and