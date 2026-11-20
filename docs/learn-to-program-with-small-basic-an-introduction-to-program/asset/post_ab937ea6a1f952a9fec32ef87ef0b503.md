
## Constant Initialization

The following code snippet shows how to initialize the first 10 elements of a tasty array (named scoobySnack) with a constant value of 0:

```
For N = 1 to 10
    scoobySnack[N] = 0
EndFor
```

The For loop repeats 10 times. In the first iteration, the value of N is 1, so the loop sets scoobySnack[1] = 0. In the second iteration, the value of N is 2, so the loop sets scoobySnack[2] = 0, and so on. This creates an array with 10 elements, all of which are 0.

## Random Initialization

You can also fill the elements of the scoobySnack array with random numbers, like this:

```
For N = 1 to 10
    scoobySnack[N] = Math.GetRandomNumber(5)
EndFor
```

The For loop iterates 10 times. In the Nth iteration, the element at index N, scoobySnack[N], is assigned a random number between 1 and 5. Try displaying the value of scoobySnack to see what random numbers you get! Hint: add the following statement after you set scoobySnack[N] inside the For loop:

```
TextWindow.WriteLine(scoobySnack[N])
```

## Formula Initialization

You can also initialize the elements of an array using a formula. In this example, you'll set the Nth element of the scoobySnack array to N * 8; this code will store the multiplication table of eight in your array:

```
For N = 1 to 10
    scoobySnack[N] = N * 8
EndFor
```

Add the code to display the value of scoobySnack to see the results!

## User Initialization

What if you want to initialize the elements of your array using values entered by a user? The following program prompts the user to enter five numbers and press ENTER after each number. The program then starts a For loop to read the five numbers and store them in thunderCat[1], thunderCat[2], ..., thunderCat[5].

```
TextWindow.WriteLine("Enter 5 numbers. Press Enter after each one.")
For N = 1 To 5
    thunderCat[N] = TextWindow.ReadNumber()
EndFor
```

This technique is very useful for storing lots of data from a user. What other collections of data might you ask for? How about breakfastMenu, favoriteGames, bestPasswords, funnyJokes, or frozenNames?

> **TRY IT OUT 15-2**
>
> Write a program that fills an array called skeleton with even integers from 20 to 40 (for example, skeleton[1] = 20, skeleton[2] = 22, ... ).

## Displaying Arrays

Let's say we have an array named age that holds the ages of three brothers, like this:

```
age[1] = 14
age[2] = 15
age[3] = 16
```

You can display the contents of this array in two ways. The first and easiest way is to pass the array's name to the WriteLine() method, like this:

```
TextWindow.WriteLine(age)
```

Here's the output of this statement:

```
1=14;2=15;3=16;
```

This statement displays the elements of the array on a single line separated by semicolons. Each token in this string shows the index and the value of the array's element at that index. Can you see now where the array's string initializer syntax came from?

If you want to display the array in an easier-to-read format, you can use a For loop to display each element of the array in its own row:

```
For N = 1 To 3
    TextWindow.WriteLine("age[" + N + "] = " + age[N])
EndFor
```

Here's the output of this loop:

```
age[1] = 14
age[2] = 15
age[3] = 16
```

If you're working with a short array, it's fine to display it on a single line. But if you're working with a lot of data, it's best to display the array in a format that's easy to read.

> **TRY IT OUT 15-3**
>
> Write a program that fills an array called burps with five random numbers between 80 and 100 and then displays the array. Try displaying the array by passing the array's name to TextWindow.WriteLine() and then using a For loop. Which looks nicer?

## Processing Arrays

Many programs involve processing the elements of an array, such as adding them and finding their average, minimum, maximum, and so on. You'll learn how to do these tasks in this section.

## Finding the Sum

A superhero named Super Here-O wants to know how much money he rescued from 10 robbers in his town. The following program lets Super Here-O enter the amounts he rescued into an array named moneyReturned. The program finds the sum of all the elements of this array:

```
sum = 0
TextWindow.WriteLine("Enter the 10 amounts that were returned.")
For N = 1 To 10
    moneyReturned[N] = TextWindow.ReadNumber()
    sum = sum + moneyReturned[N]
EndFor
For N = 1 To 10
    TextWindow.Write("$" + moneyReturned[N])
    TextWindow.WriteLine(" rescued from robber " + N)
EndFor
TextWindow.WriteLine("$" + sum + " was rescued by Super Here-O!")
```

To find the sum, you start by initializing the sum variable to 0. You then run a For loop to read each element of the moneyReturned array and add it to the sum variable. When the loop terminates, you start another loop to show how much money was rescued from each robber, and then display the total amount returned. Run the program to find out whether it's enough money to buy a new superhero spandex suit!

## Finding the Maximum Element

Say you're competing with nine of your good friends to see who has the most friends on Facebook. Use the following code snippet to find the largest value in an array named friends:

```
friends = "1;10;2;30;5;4;10;15;5;6;8;7;1;8;23;9;6;10;11"
max = friends[1]
For N = 2 To 10
    If friends[N] > max Then ' Nth element is larger than max
        max = friends[N] ' update max to hold the new maximum
    EndIf
EndFor
TextWindow.WriteLine("The most friends is " + max + ".")
```

First, we filled the 10 elements of the friends array with the number of Facebook friends that you and your nine closest friends have. In this example, your first friend has 10 friends, your second friend has 30, your third friend has 5, and so on, and you (number 10 in the array) have 11 friends. Feel free to change these numbers. The program starts by assuming that the first element, friends[1], is the largest. It then enters a loop that examines the remaining elements of the array, starting at the second element. Every time it finds a number larger than the current maximum, it updates the maximum, max, to that number. When the loop terminates, the maximum value displays.

## Using String Values in Arrays

Arrays aren't restricted to numbers. You can also use arrays to store strings. Let's say, for example, that you want to create an array to store the names of the books in your collection. You could initialize this array:

```
book[1] = "The Hobbit"
book[2] = "Little Women"
book[3] = "My Little Pony vs Hello Kitty"
```

**NOTE** You could also use a string initializer to initialize the book array like this (make sure the entire statement is on one line):

```
book = "1;The Hobbit;2;Little Women;3;My Little Pony vs Hello Kitty"
```

### TRY IT OUT 15-4

Write a program that fills two arrays (noun and verb) with plural nouns and verbs of your choice. Have the program display random sentences in this form: noun verb noun (for example, dogs delight cats).

## Saving Records

You can mix different data types within a single array. You can store numbers, both whole and decimal, and strings as different elements in the same array. For example, the following array is valid. (Do you know this building?):

```
arr[1] = 1600
arr[2] = "Pennsylvania Avenue NW"
arr[3] = 20500
```

The first and third elements of this array are numbers. The second element is a string. These three elements could represent a home's number, its street name, and its ZIP code, respectively. This is one way to create a record, which is a collection of related pieces of data, in Small Basic.

Whew! Well, we've covered more than enough to solve oodles of problems. Now let's spend some time writing fun programs!

## Using Indexed Arrays

The first example in this section shows you how to select random elements from an array. The second example simulates a Magic 8 Ball game in which the computer provides randomly selected answers to a player's questions. Let's get random!

## Random Selection

Let's say we have a bag that contains 10 balls numbered 1 through 10, and we want to take out five random balls (see Figure 15-4). We'll write a program that randomly selects five balls and then displays their numbers.

![](img/4f18c322037ed1f8f46837dd6e5e99d0_229_0.png)

Figure 15-4: Randomly selecting five balls from a bag
