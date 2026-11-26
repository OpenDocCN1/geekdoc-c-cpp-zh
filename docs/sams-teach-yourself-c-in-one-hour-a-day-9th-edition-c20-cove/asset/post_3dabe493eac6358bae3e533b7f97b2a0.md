
## Listing 29.8 Combining Adaptors by Using the Pipe Symbol (|)

### Input

```
0: #include <ranges>
1: #include <vector>
2: #include <iostream>
3: using namespace std;
4:
5: // concept ranges::view limits parameter type to view
6: template<ranges::view T>
7: void DisplayView(T& view)
8: {
9:     for (auto element : view)
10:       cout << element << ' ';
11:
12:     cout << endl;
13: }
14:
15: int main()
16: {
17:     vector<int> nums{ 1, 5, 202, -99, 42, 50 };
18:     auto viewAllElements = nums | std::views::all;
19:     cout << "View of all elements in the collection: ";
20:     DisplayView(viewAllElements);
21:
22:     auto lambdaIsEven = [](auto num) { return (num % 2) == 0; };
23:     auto viewEvenInRev = nums | views::reverse | views::filter(lambdaIsEven);
24:     cout << "View even numbers in reverse: ";
25:     DisplayView(viewEvenInRev);
26:
27:     auto viewEvenInReverseTopTwo = nums | views::reverse
28:         | views::filter(lambdaIsEven) | views::take(2);
29:     cout << "View first two even numbers in reverse: ";
30:     DisplayView(viewEvenInReverseTopTwo);
31:
32:     return 0;
33: }
```

### Output

View of all elements in the collection: 1 5 202 -99 42 50
View even numbers in reverse: 50 42 202
View first two even numbers in reverse: 50 42

## Analysis

Lines 18, 23, and 27 demonstrates how adapters are combined to give you the view you seek. Using adapters is a new way of programming in C++, and it might seem foreign at first. However, you'll come to appreciate the fact that you can quickly use adapters to implement the same logic that would require multiple steps using algorithms. Using algorithms would require more lines of code and might be slow as well. Views and adapters have made C++ code more intuitive and can save you a good number of lines of code and processing steps as well!!

## Summary

This lesson familiarized you with the dramatic changes introduced with C++20, including concepts, ranges, views, and adapters. These new features are not required to write good C++ programs, but they represent a major modernization to the language. In the next few years, you will see more and more C++ code adopting these changes, and you're now set up to understand such code and develop your skills further. Don't stop at the examples in this book; explore the ranges library online to develop your skills further.

## Q&A

Q. I am not able to compile the examples in this lesson. What am I doing wrong?

A. As of this writing, not every compiler consistently and completely supports C++20 features. This code has been successfully tested using g++ Version 12.0 and MSVC Version 16.10. You have to specifically enable C++20 language features in your compiler, as mentioned earlier in this lesson.

Q. Why use concepts when you can use DisplayView() (as shown in Listing 27.8) without concepts?

A. You can program DisplayView() to accept an auto parameter without using a concept to restrict the parameter type, like this:

```
void DisplayView(auto view)
```

If you used this parameter, the code in Listing 29.8 would compile. You would even save a line of code. The use of concepts is optional. When things go wrong, though, and DisplayView() is used for types that are not necessarily views, the compiler may deliver complicated error messages. Concepts help the designer of a template class or function enforce the use of that class or function within specified constraints. Any failure to meet these defined constraints (that is, concepts) will result in simpler compiler error messages that accelerate the correction process.

## Workshop

The Workshop provides quiz questions to help you solidify your understanding of the material covered and exercises to provide you with experience using what you've learned. Try to answer the quiz and exercise questions before checking the answers in Appendix E and be certain you understand the answers before continuing to the next lesson.

## Quiz

- 1. What header would you include to use concepts to help validate a type as integral?
- 2. Are all views ranges, and are all ranges also views?
- 3. What do you call the logic (algorithm) that acts on a collection to create a view?

## Exercises

- 1. BUG BUSTERS: If you replace Line 20 in Listing 29.8 with the following code, it won't compile:

  DisplayView(nums);

  Why is this the case?

- 2. What changes would you need to make to the declaration of `DisplayView()` so that the code in Listing 29.8, with the change shown in Exercise 1, will compile?

- 3. Compose a view that consists of the square of three elements taken from the end of a collection.

## Lesson 30. C++20 Threads

The ability to write high-performance applications is one reason why C++ is often chosen over other programming languages. The time has come to learn how recent developments in C++ help you program multithreaded applications for high-performance computing.

In this lesson, you learn

- The basics of threads and multithreading
- C++20 multithreading support improvements

### Multithreading

Multithreaded applications take advantage of processor capabilities to perform certain tasks concurrently. The threads run in parallel, allowing the OS to utilize multiple cores. Although it is beyond the scope of this book to discuss threads and multithreading in detail, I introduce this topic and give you a head start toward high-performance computing.

### What Is a Thread?

Application code always runs in a thread. A thread is a synchronous execution entity in which instructions are executed one after another. The code inside main() is considered to execute the main thread of the application. In this main thread, you can create new threads that can run in parallel. Applications that are composed of one or more threads running in parallel, in addition to the main thread, are called multithreaded applications.

The OS dictates how threads are to be created. You create threads by calling application programming interfaces (APIs) supplied by the OS. Different OSs support different APIs for multithreading, and there have been many attempts at wrapper libraries that support portable thread creation and synchronization. C++20 has standardized the creation and simple synchronization of threads. You can therefore use platform-independent C++ code in creating multithreaded applications.

### Why Program Multithreaded Applications?

Multithreading is useful in scenarios where certain activities need to be executed in parallel. Imagine that you are one among 100,000 users using a popular shopping portal at a given moment. The web server, of course, cannot keep thousands of users waiting. The web server creates multiple threads to service multiple users at the same time. If the web server is running on a multiple-core processor or a multiple-processor cloud, the multithreaded architecture gets to extract the best of the available infrastructure and provide optimal user experience.

Another common example of multithreading is an application that does some work in addition to interacting with the user, such as via a progress bar. Such applications are often divided into a user interface thread, which displays and updates the user interface and accepts user input, and a worker thread, which does the work in the background. A tool that defragments your disk is one such application. After you press the start button, a worker thread is created that starts with the scan and defragmenting activity. At the same time, the user interface thread displays progress and also gives you the option to cancel the defragmentation. Note that for the user interface thread to show progress, the worker thread that does the defragmentation needs to regularly communicate what is happening. Similarly, for the worker thread to stop working when you cancel, the user interface thread needs to communicate a stop message.

### Note

> A multithreaded application typically needs threads to “talk” to each other so that the application can function as a unit. Sequence is important, too. In the preceding example, you want the user interface thread to end after the defragmentation worker thread has ended—and not before. In such situations, one thread needs to wait on another.
>
> The act of making threads wait on one another is called thread synchronization.

### Using the C++20 Thread Library

C++20 has simplified programming of multithreaded applications through the helper class std::jthread.

### Tip

> To use multithreading functionalities, include this header:
>
> ```
> #include <thread>
> ```

Listing 30.1 shows a simple application comprising a main thread and a worker thread. It displays a line on the screen at one-second intervals.

### Note

> As of this writing, popular compilers do not consistently support the C++20 features explained in this lesson. Be sure to use the latest versions of your favorite compiler when trying the code examples provided in this lesson. Do not let compiler errors dishearten you. Use this lesson to understand the features so that you’re ready to consume them as soon as they’re better supported by your compiler.
