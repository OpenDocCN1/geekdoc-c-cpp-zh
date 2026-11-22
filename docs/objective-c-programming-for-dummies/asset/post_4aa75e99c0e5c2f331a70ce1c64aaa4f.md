
This places 100.00 in the first element in an array (again, element 1 is at index 0).

You can also initialize arrays when you create them. For example

```
double europeTransactionsArray [2] = {100.00, 200.00};
```

creates a two-element array of doubles. You can access an element in the arrays as though it is a normal variable by doing the following:

```
transaction1 = europeTransactionsArray[0];
```

### Expanding to multidimensional arrays

One useful aspect of arrays is multidimensional arrays. For example

```
int twoDArray[3][3] = {{1,2,3}, {4,5,6}, {7,8,9}};
```

declares and initializes an array that has two dimensions, like a tic-tac-toe board. You can make three-dimensional arrays, and even more.

Although no multidimensional array objects exist, in Objective C you could have an array of arrays that accomplish the same thing. Arrays of arrays are used extensively in Mac OS X and iOS programming, and you can find them used in some of the samples in their respective Dev Center sites.

The following code shows a two-dimensional array in C, and the way to simulate that two-dimensional array in Objective-C. No applause — I leave you to figure this out on your own:

```
int main() {
    int twoDArray[3][3] = {{1,2,3}, {4,5,6}, {7,8,9}};
    NSLog (@"twoDArray[2][2] is %i", twoDArray[2][2]);

    NSArray *array1 = @[ @1, @2, @3 ];
    NSArray *array2 = @[ @4, @5, @6 ];
    NSArray *array3 = @[ @7, @8, @9 ];

    NSArray *arrayOfArrays = @[ array1, array2, array3 ];
    NSLog (@"NSArray of NSArrays equivalent is %i", [[[arrayOfArrays objectAtIndex:2] objectAtIndex:2] intValue]);
}
```

The result is

```
twoDArray[2][2] is 9
NSArray of NSArrays equivalent is 9
```

### Finishing up with the main function

Arrays can be passed as a parameter in C. To accept arrays as parameters, the only thing that you have to do when declaring the function is to specify that its argument is an array by using its identifier and a pair of void brackets []. For example, the function

```
void someFunction (int arg[])
```

accepts a parameter that is an array of ints.

Now that you understand arrays, I can finally explain the argument list in the main function:

```
int main (int argc, const char * argv[]) {
```

The name of the variable argc stands for argument count and contains the number of arguments passed to the program. The name of the variable argv stands for argument vector and is a one-dimensional array of strings; that's what a char* is in C (but because you won't be using them, I won't be going any farther into C strings in this book).

This finally (and thankfully) closes the chapter on main.

## Chapter 8

### Using the Debugger

### In This Chapter

- Knowing how things can go wrong
- Using Xcode's Debugger
- Finding and fixing logic errors with the Debugger

Now that things have gotten a little more interesting, so will the errors.

Let's face it. You are always going to have errors. No matter how good you are, how much experience you have, how careful you are, or even how smart you are, they are a programming fact of life.

You'll come up against three kinds of errors. Each one has a unique personality and associated techniques for finding and correcting. Here is a list of the three types you'll find:

- Syntax errors
- Runtime errors
- Logic errors

The last two types, runtime and logic errors, are what are commonly referred to as "bugs."

### Identifying the Usual Suspects

Although no exercise is in this chapter, you can follow along with me if you like by using the project in the Chapter 8 Start Here folder in the Chapter 8 folder at the website. Or, you can use the project that you used at the end of Chapter 7.

### Catching syntax errors

As I mention earlier in this book, compilers take your source code and turn it into something that the computer understands. For that process to go smoothly, the source code you give the compiler has to be something it understands. All the operations and framework functionality I cover in Chapter 4 and continue to cover have to be coded in a certain way, and the compiler expects that you follow those rules (syntax). When you don’t, it gets visibly angry — so when you type something other than what’s in the subtlety rather than what you expect, the compiler suddenly has no idea what you’re talking about and generates a syntax error. In Figure 8-1, you can see what happens when I accidentally delete the opening { after int main(int argc, const char * argv[]) at line 13 — if you try this yourself, it may take a second or two to update the display.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_215_0.png)

Figure 8-1: Syntax error.

It’s generally better to ignore the subsequent errors after the first syntax error because they may be (and frequently are) a consequence of that first error. You can see that in Figure 8-1. In this case, because of the first error, the compiler is not expecting code execution statements such as [NSNumber alloc], and you get the subsequent syntax errors as a result.

If you click the Show the Issue navigator on the navigator selector bar, you'll see the results of your compile in the navigator area in Figure 8-2 (select Product>Build to tell Xcode to try to build the error-prone project). If you click an error in the Issue navigator pane, the error message bubble animates so that you can find it in the Editor pane. In addition, double-clicking the error message in the top pane opens a new window and animates the error message in that window as well.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_216_0.png)

Figure 8-2: Build Results window.

You may have noticed that my Editor area is now displaying line numbers. I did that by choosing Xcode>Preferences (as you do in Chapter 2), selecting Text Editing on the toolbar, and then selecting the Show Line Numbers check box.

Fortunately, syntax errors are the most obvious of errors out there — when you have one, your program won't compile, much less run, until the error is fixed. Many of the syntax errors are a result of typographical errors like those I just mentioned. Others occur when you try to pass the wrong argument type to a message or function. You can see an example in Figure 8-3 when I try to pass in a string rather than a double to the createBudget:withExchangeRate: method at line 31.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_217_0.png)

Figure 8-3: Wrong argument type.

### Fixing it with Live Issues and Fix-It

Xcode comes with built-in features to help you find and fix errors like these in your code. *Live Issues* is part of the Apple LLVM compiler, and it continuously evaluates your code in the background and alerts you to coding mistakes. Before this feature came along, you had to build your app first, and trust me, this new way saves lots of time and effort.

But not only is Live Issues happy to point out your mistakes, *Fix-it* will also offer (when it can) to fix the problem for you. Clicking the error displays the available Fix-its, such as correcting an assignment to a comparison, repairing a misspelled symbol, or appending a missing semicolon. With a single keyboard shortcut, you can instantly have the error repaired and you can continue coding. Fix-it marks syntax errors with a red underline or a caret at the position of the error and with a symbol in the gutter — the space to the left of the line numbers.

For example, in Figure 8-4, the semicolon is missing after the `NSString *englishDollarTransaction = @100.00` statement. (Notice the error indicator — the red circle with exclamation point — in the Activity viewer, your Go To place for showing status messages, build progress, and errors). Pressing Return will automatically fix this problem. This is a very useful feature and will cut down your debugging time significantly (especially if you actually use it).

![](img/c8314d682c4965b9dbd970a67d5e0ed1_218_0.png)

### Crashing with runtime errors

Runtime errors cause your program to stop executing — this is commonly known as a “crash.” You are probably familiar with that happening to programs you are using, and it’s quite annoying. But it’s a little different when it happens to a program you have written. You can see the result of that at line 36 in Figure 8-5 for a Foundation Command Line Tool, although when you are running on a Mac as an application or on an iPhone simulator, or an iOS device itself, you get other kinds of messages. Don’t worry, while a message may not tell you why, the fact that it is a runtime error is usually obvious.

Runtime errors can be created in all sorts of ways. However, you can rule out one way: at least it wasn’t a syntax error (although it could be a warning that you ignored). You might have had data that you didn’t expect (a division-by-zero error, for example), or you had a problem with an argument you used in a message. Sometimes you even get some build warnings for these errors; sometimes you’re blindsided by a crash. At other times, instead of crashing, the program may “hang” and become incommunicado.
