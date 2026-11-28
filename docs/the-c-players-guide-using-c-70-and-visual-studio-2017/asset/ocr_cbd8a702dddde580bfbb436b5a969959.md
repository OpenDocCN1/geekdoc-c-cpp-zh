![](bbox=[0.78, 0.13, 0.94, 0.26])

# Arrays

# In a Nutshell

+   - Arrays store collections of related objects of the same type.
+   - To declare an array, you use the square brackets: `int[] numbers;`
+   - To create an array, you use the `new` keyword: `int[] scores = new int[10];`
+   - You can also use collection initializer syntax: `int[] scores = new int[] { 1, 2, 3, 4, 5 };`
+   - You can access and modify values in an array with square brackets as well: `int firstScore = scores[0];` and `scores[0] = 44;`
+   - Indexing of arrays is 0-based, so 0 refers to the first element in the array.
+   - You can create arrays of anything, including arrays of arrays: `int[][] grid;`
+   - You can also create multi-dimensional arrays: `int[,] grid = new int[5, 4];`
+   - You can use the `foreach` loop to easily loop through an array and do something with each item in the array: `foreach(int score in scores) { /* ... */ }`

In this chapter, we’ll take a look at arrays. Arrays are a variable type that allows us to group multiple items of the same type together into a single collection. This chapter discusses how to make and use arrays, a few samples of using them, how to make multi-dimensional arrays, and then wrap up with a discussion of the last type of loop that we didn’t discuss in the previous chapter.

# What is an Array?

An `array` is a way of keeping track of a group of many related things of the same type in a single collection. Imagine that you have a high score board in a game, with 10 high scores on it. Using only the tools we know so far, you could create one variable for every score that you want to keep track of. For example:

```
```
int score1 = 100;
int score2 = 95;
int score3 = 92;
// Keep going to 10 ...
```
```

That’s one way to do it. But what if you had 10,000 scores? All of a sudden, creating that many variables to store scores becomes overwhelming.