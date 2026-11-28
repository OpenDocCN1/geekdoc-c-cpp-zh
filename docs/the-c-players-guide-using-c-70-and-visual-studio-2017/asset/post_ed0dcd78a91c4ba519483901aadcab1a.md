
Console.WriteLine(x);
}
```

In this code sample, all of the numbers will get printed out with one exception. 3 gets skipped because of the **continue** statement. When it hits that point, it jumps back up, runs the **x++** part of the loop, checks the **x < 10** condition again, and continues on with the next cycle through the loop.

## Nesting Loops

Like with if statements it is possible to nest loops. And to put if statements inside of loops and loops inside of if statements. You can go absolutely crazy with all of this control!

Let's go through a couple more complete examples.

I'm going to repeat a really simple example that I remember from when I first started learning to program. (Back then, it was C++, not C#, and we had to walk uphill both ways to school, and define our own **true** and **false**!) The task was to write a loop that would print out the following (you were only allowed to have the "*" character in your program once):

```
**********
**********
**********
**********
**********
```

The code below accomplishes this:

```
for(int row = 0; row < 5; row++)
{
    for(int column = 0; column < 10; column++)
        Console.Write("*");
    Console.WriteLine(); // This makes it wrap around to the beginning of the line.
}
```

Let's try a harder one. If we want to do this:

I should probably mention (because I'm sure you're wondering) that programmers seem to love 0-based indexing, meaning we love to start counting at 0. (There's actually a good reason for this, which we'll look at a little bit more when we look at arrays in the next chapter.)

You'll see that I've done this frequently in these samples. I start with row and column at 0, and go up to the amount I want (10 in this case), but not including it. That does it 10 times. You could do it starting at 1, and use row <= 10 instead, but what I wrote is more typical of a programmer.

## Try It Out!

Print-a-Pyramid. Like the star pattern examples that we saw earlier, create a program that will print the following pattern:

```
*
**
***
****
*****
******
*******
********
```

If you find yourself getting stuck, try recreating the two examples that we just talked about in this chapter first. They're simpler, and you can compare your results with the code included above.

This can actually be a pretty challenging problem, so here is a hint to get you going. I used three total loops. One big one contains two smaller loops. The bigger loop goes from line to line. The first of the two inner loops prints out the correct number of spaces, while the second inner loop prints out the correct number of stars.

## Try It Out!

FizzBuzz. We now know everything we need to be able to do a popular test problem in programming: the FizzBuzz problem. This is a simple little toy problem that many people who claim to know a particular programming language seem to struggle with.

If you can complete this problem, you're probably better off than half of the other people in the world who claim to know C#. It's actually a sad state of affairs, because the problem is so simple, but even still, it is a fact that many people who claim to know C# (or another language) can't even write this simple program in it. (Admittedly, they are frequently asked to do this on a whiteboard in a job interview and don't have a compiler to check their work, which makes the problem harder.)

The challenge is to print out all of the numbers from 1 to 100. Except if a number is a multiple of 3, print out the word "Fizz" instead. If the number is a multiple of 5, print out "Buzz". If a number is a multiple of both 3 and 5 (like 15 or 30) then print out "FizzBuzz". For example, "1 2 Fizz 4 Buzz Fizz 7 8 Fizz Buzz...".

A couple of things to remember that seem to derail people: Be sure you're going through the numbers 1-100, not 0-99, and you'll likely use the remainder operator (%) which can be used to determine if something is a multiple of another number.

## Still to Come: Foreach

It is worth mentioning that we have one more type of loop to discuss, which we'll do in the next chapter: the foreach loop. I only bring that up because a full discussion of loops has to include this type of loop. But the foreach loop makes the most sense in conjunction with arrays, which we'll be talking about next.

![](img/ddddba3d039d43c8e99a6f6b423dd855_102_0.png)

## Arrays

### In a Nutshell

- Arrays store collections of related objects of the same type.
- To declare an array, you use the square brackets: `int[] numbers;`
- To create an array, you use the `new` keyword: `int[] scores = new int[10];`
- You can also use collection initializer syntax: `int[] scores = new int[] { 1, 2, 3, 4, 5 };`
- You can access and modify values in an array with square brackets as well: `int firstScore = scores[0];` and `scores[0] = 44;`
- Indexing of arrays is 0-based, so 0 refers to the first element in the array.
- You can create arrays of anything, including arrays of arrays: `int[][] grid;`
- You can also create multi-dimensional arrays: `int[,] grid = new int[5, 4];`
- You can use the `foreach` loop to easily loop through an array and do something with each item in the array: `foreach(int score in scores) { /* ... */ }`

In this chapter, we’ll take a look at arrays. Arrays are a variable type that allows us to group multiple items of the same type together into a single collection. This chapter discusses how to make and use arrays, a few samples of using them, how to make multi-dimensional arrays, and then wrap up with a discussion of the last type of loop that we didn’t discuss in the previous chapter.

### What is an Array?

An `array` is a way of keeping track of a group of many related things of the same type in a single collection. Imagine that you have a high score board in a game, with 10 high scores on it. Using only the tools we know so far, you could create one variable for every score that you want to keep track of. For example:

```
int score1 = 100;
int score2 = 95;
int score3 = 92;
// Keep going to 10 ...
```

That’s one way to do it. But what if you had 10,000 scores? All of a sudden, creating that many variables to store scores becomes overwhelming.

## Chapter 13 Arrays

This brings us to arrays. Arrays are perfect for keeping track of things like this, since they could store 10 scores or 10,000 scores in a way that is both easy to create and easy to work with.

### Creating Arrays

Declaring an array is very similar to declaring any other variable. You give it a type and a name, and you can initialize it at the same time if you want. You declare an array using square brackets ([ and ]).

```
int[] scores;
```

The square brackets here indicate that this is an array, not just a single int. This declares an array variable which can contain multiple ints. Like with all other types that we've discussed so far, this is basically just a named location in memory to stick stuff. To actually *create* a new array and place it in the variable, use the **new** keyword and specify the number of elements that you'll have in the array:

```
int[] scores = new int[10];
```

In the first example, we had not yet assigned a value to the array variable. We had just declared it, reserving a spot for it. In this second example, our array now exists and has room for 10 items in it.

Once we have set a size for an array, we can't change it. We can change the individual values in the array (we're still coming to that) but not the size. You can, however, create a new array with a different size, copy the values over into part of the new, larger array, and then assign that back in to your array variable. The variable itself doesn't care how large the array is specifically.

On the other hand, if you truly want resizable collections, you should use the **List** type, which we'll talk about in Chapter 25.

By the way, this is the first time we're seeing the **new** keyword, but it won't be the last. We use this keyword to create things that aren't just simple primitive data types. We'll see this come back in a big way later, when we start looking at classes in Chapter 17.

Arrays aren't limited to ints. You can make arrays of anything. For example, here's an array of *strings*:

```
string[] names = new string[10];
```

(For those coming from a C++ background, you may be wondering if there is a *delete* keyword, and when and how to clean things up. While C++ requires you to clean up memory that you are no longer using with *delete*, C# doesn't require or even allow this. C# uses managed memory, and uses garbage collection to clean up things that are no longer in use. We'll look at this in more detail in Chapter 16.)

### Getting and Setting Values in Arrays

Now that we have an array declared and created, we can assign values to specific spots in the array. To access a specific spot in the array, we use the square brackets again, along with what is called a *subscript* or an *index*, which is a number that tells the computer which of the *elements* (things in an array) to access. For example, to put a value in the first spot of an array, we would use the following:

```
scores[0] = 99;
```

You can see here that the first spot in the array is number 0. It is very important to remember that array indexing is 0-based. If you forget about 0-based indexing, and start with 1, you'll run into what are called "off-by-one" errors, because you're on the wrong number.

You can access any value in an array by using the same technique:
