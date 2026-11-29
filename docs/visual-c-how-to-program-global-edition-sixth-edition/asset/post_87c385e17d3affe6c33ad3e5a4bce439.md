
multiples of that prime. It then moves to the next number not yet filtered out, which is the next prime, then eliminates all of its multiples. It continues until all nonprimes have been filtered out. Algorithmically, we begin with element 2 of the bool array (ignoring elements 0 and 1) and set the elements at all indices that are multiples of 2 to false to indicate that they’re divisible by 2 and thus not prime. We then move to the next array element, check whether it’s true, and if so set all of its multiples to false to indicate that they’re divisible by the current index. When the algorithm completes, all indices that contain true are prime, as they have no divisors. The Sieve of Eratosthenes in this example is implemented by methods FindPrimes (lines 48–77) and IsPrime (lines 81–99). Each time IsPrime determines that a specific number is prime, it immediately eliminates all multiples of that number. As implemented, the algorithm in this example is intentionally inefficient. Exercise 23.10 discusses why and asks you to modify the program.

## Constructor

Class FindPrimesForm’s constructor (lines 16–21) sets progressBar’s Minimum property to 2—the first prime number—and sets the percentageLabel’s Text to 0 formatted as a whole-number percentage. In the format specifier P0, P indicates that the value should be formatted as a percentage and 0 indicates zero decimal places.

## async Method getPrimesButton_Click

When the user enters a number in the maxValueTextBox and presses the Get Primes Button, method getPrimesButton_Click (lines 24–45) is called. This method is declared async because it will await the results of the FindPrimes method. Line 27 gets the maximum value entered by the user, then line 30 creates a bool array with that number of elements and fills it with true values. The elements with indices that are not prime numbers will eventually be set to false. Enumerable static method Repeat creates a list of elements containing its first argument’s value. The second argument specifies the length of the list. We then call ToArray on the result to get an array representation of the elements. Repeat is a generic method—the type of the list it returns is determined by the first argument’s type.

Lines 33–40 reset the Cancelled property to false and reset the GUI to prepare to determine the prime numbers. Lines 39–40 reset the progressBar’s Value to the Minimum value and set Maximum to the new value entered by the user. As we test each number from 2 to the maximum to determine whether it’s prime, we’ll set the progressBar’s Value property to the current number being tested. As this number increases, the progressBar will fill proportionally with color to show the asynchronous task’s progress.

Line 43 calls async method FindPrimes to begin the process of finding prime numbers. Upon completion, FindPrimes returns the number of primes less than the maximum value entered by the user, which the app then displays at line 44.

## async Method FindPrimes

The async method FindPrimes implements the Sieve of Eratosthenes algorithm, displays the primes that are found and updates the progressBar and percentage completion. Line 50 initially sets primeCount to 0 to indicate that no primes have been found yet. Lines 53–66 iterate through the values from 2 up to, but not including, the maximum entered by the user. For each value, line 56 launches an async Task to determine whether that value is prime and awaits the Task’s result. When that result is returned, if it’s true, line 58 increments primeCount to indicate that a prime number was found and line 59 appends that number's string representation to the primesTextBox's text—thus displaying one of the intermediate results. Regardless of whether a value is prime, lines 62–64 calculate the percentage of the loop that has completed so far and display that percentage, and line 65 updates the progressBar's Value.

At any point during the execution of FindPrimes, the user could click the app's Cancel Button, in which case property Canceled will be set to true and the loop will terminate early. If this occurs, lines 67–72 display "Canceled" in the primesTextBox.

## Method IsPrime

Method IsPrime (lines 81–99) is called by async method FindPrimes to perform part of the Sieve of Eratosthenes. IsPrime tests whether its value argument is prime by checking the corresponding element in array primes (line 85). If value is prime, lines 88–91 set to false the primes elements at all indices that are multiples of value, then line 93 returns true to indicate that value is prime; otherwise, the method returns false.

## Method cancelButton_Click

When the user clicks the Cancel Button, method cancelButton_Click (lines 102–107) sets property Canceled to true, then enables the Get Primes Button and disables the Cancel Button. When the condition at line 53 is evaluated next, the loop in method FindPrimes terminates.

## 23.8 Wrap-Up

In this chapter, you learned how to use the async modifier, await operator and Tasks to perform long-running or compute-intensive tasks asynchronously. You learned that tasks that proceed independently of one another are said to execute asynchronously and are referred to as asynchronous tasks.

We showed that multithreading enables threads to execute concurrently with other threads while sharing application-wide resources such as memory and processors. To take full advantage of multicore architecture, we wrote applications that processed tasks asynchronously. You learned that asynchronous programming is a technique for writing apps containing tasks that can execute asynchronously, which can improve app performance and GUI responsiveness in apps with long-running or compute-intensive tasks.

To provide a convincing demonstration of asynchronous programming, we presented several apps:

- The first showed how to execute a compute-intensive calculation asynchronously in a GUI app so that the GUI remained responsive while the calculation executed.
- The second app performed two compute-intensive calculations synchronously (sequentially). When that app executed, the GUI froze because the calculations were performed in the GUI thread. The third app executed the same compute-intensive calculations asynchronously. We executed these two apps on single-core and dual-core computers to demonstrate the performance of each program in each scenario.
- The fourth app used class HttpClient to interact with the Flickr website to search for photos. You learned that class HttpClient is one of many built-in .NET Framework classes that can initiate asynchronous tasks for use with async and await.
- The last app demonstrated how to show an asynchronous task’s progress in a ProgressBar.

In the online chapters, we begin with an introduction to ASP.NET for building web-based applications in C# and .NET. The ASP.NET chapter is the first of several bonus online chapters. See your book’s inside front cover for information on accessing these via the book’s Companion Website. For a list of the online chapters, visit the book’s web page at

http://www.deitel.com/books/VCScharpTP6

## Summary

### Section 23.1 Introduction

- Computers can perform operations concurrently.
- Tasks that proceed independently of one another are said to execute asynchronously and are referred to as asynchronous tasks.
- Only computers that have multiple processors or cores can truly execute multiple asynchronous tasks concurrently.
- Visual C# apps can have multiple threads of execution, where each thread has its own method-call stack, allowing it to execute concurrently with other threads while sharing them with their application-wide resources such as memory and processors. This capability is called multithreading.
- Operating systems on single-core computers create the illusion of concurrent execution by rapidly switching between activities (threads).
- Today’s multicore computers, smartphones and tablets enable computers to perform tasks truly concurrently.
- Asynchronous programming is a technique for writing apps containing tasks that can execute asynchronously, which can improve app performance and GUI responsiveness in apps with long-running or compute-intensive tasks.
- The async modifier and await operator greatly simplify asynchronous programming, reduce errors and enable your apps to take advantage of the processing power in today’s multicore computers, smartphones and tablets.
- In .NET, many classes for web access, file processing, networking, image processing and more provide methods that return Task objects for use with async and await, so you can take advantage of this new asynchronous programming model.

### Section 23.2.1 async Modifier

- The async modifier indicates that a method or lambda expression contains at least one await expression.
- An async method executes its body in the same thread as the calling method.

### Section 23.2.2 await Expression

- When an async method encounters an await expression: If the asynchronous task has already completed, the async method simply continues executing. Otherwise, program control returns to the async method’s caller until the asynchronous task completes execution. When the asynchronous task completes, control returns to the async method and continues with the next statement after the await expression.
