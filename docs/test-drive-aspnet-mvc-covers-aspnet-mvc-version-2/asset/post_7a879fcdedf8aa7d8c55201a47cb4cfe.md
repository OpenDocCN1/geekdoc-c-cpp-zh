
> The test of a first-rate intelligence is the ability to hold two opposed ideas in the mind at the same time and still retain the ability to function.
>
> > F. Scott Fitzgerald

## Chapter 2

## Test-Driven Development

Before we delve deeper into the workings of MVC, we'll touch on the basics of TDD. Understanding and using this technique helps us leverage one of the most important design features of MVC: testability. In this chapter, we'll go through a simple example of TDD by applying it to the age-old "Hello World" example. If you already have a good understanding of TDD, feel free to skim or skip this chapter entirely.

### 2.1 TDD Explained

Test-driven development is a method developed by Kent Beck, author of *Extreme Programming Explained: Embrace Change* [Bec00]. It is a way to give you fast feedback about whether a piece of code works. Before there was TDD, the industry standard was to write unit tests long after the application code was complete. More commonly, you'll see lots of applications with no unit tests at all. This leads to many bugs over time, because there is no way of knowing whether new code has broken existing features. The difference that Beck introduces is to reverse this order by starting with a unit test and then writing the implementation. This approach became known as TDD. The phrase *test first* is used to describe the first step in the process of TDD where you start by writing a unit test that compiles but fails. The *test first* methodology can help drive out our code design and can reduce the occurrence of unused code, or *dead code*. Getting into the discipline of writing the test first reduces the chance of forgetting to write the test at all. It is also the approach we take for the rest of this book.

- 1. For those readers who would like to dive deeper into TDD with Microsoft .NET, I highly recommend *Pragmatic Unit Testing in C# with NUnit* [HT04].

Writing tests speeds up your development. That might seem counterintuitive at first. Adding a whole other set of test code to maintain appears to be more work, but it turns out the opposite is true. By writing tests for all the production code, you are building confidence that things are working as they’re supposed to work. You also get quick feedback on the design of your objects, because the tests act as consumers of the code. Remember that each test is small—as short as one or two lines of code. Getting a test to compile and then fail quickly is the key to practicing TDD.

When all the tests are passing, you don’t need to spend as much time debugging. Also, it means less manual testing to make sure you haven’t broken an old page while changing a seemingly unrelated function. If tests are passing, you can confidently move forward to the next feature. The three different approaches to unit testing are illustrated in Figure 2.1, on the following page.²

Let’s use an analogy to illustrate the TDD cycle. Say you read an article on F#, a functional programming language that runs on the .NET Common Language Runtime (CLR), and it piqued your interest. You’d like to know more about F# but don’t know where to start. You could buy a book on it, attend a conference that has talks on F#, or even consider going to a class on it. Although these are good ideas, most people neglect an important step: setting a goal. The Harvard School of Business conducted a study and found that the biggest differentiator between success and failure is strongly influenced by people defining a well-formed goal.³ Do you want to be able to code in F#? Understanding when to use a functional language? Be able to know how F# changes your application’s architecture? Without a goal, it’s hard to measure when you’ve been successful. A well-formed goal is something that you can define success criteria for. Suppose you said, “I want to be able to program in F#.” I’ll learn it by building a sample application.” This defines the goal and the success criteria. It will be easy to tell when you have reached your goal.

Setting and achieving goals is just like TDD:

- 1. Write a test—define a goal.
- 2. Make it compile—understand the criteria for success.

2. This diagram was originally designed by Paulo Caroli (http://www.caroli.org/) and adapted for this book.

3. http://www.lifemasters.com/en/harvard_school.html

| 方式 | 描述 | 图片 |
| --- | --- | --- |
| No Unit Tests | less time to code, more bugs over lifetime of code | ![](img/320cd084e0bdaf97366e27906718bb67_21_0.png) |
| Test Last | less time fixing bugs, but still the same amount of time overall | ![](img/320cd084e0bdaf97366e27906718bb67_21_1.png) |
| Test First | most efficient, due to less time debugging | ![](img/320cd084e0bdaf97366e27906718bb67_21_2.png) |

Figure 2.1: Testing first is the most efficient way to develop applications. Code that is written inside a test is called test code, while code that is written in our application is called functional code.

- 3. Run the test and make sure it fails—observe that the goal has not been met.
- 4. Write the functional code—try to achieve the goal.
- 5. Run the test again and watch it pass—observe that the goal has now been achieved.

The TDD cycle is illustrated in Figure 2.2, on the next page. First we write a test and get it to compile. Next, we run that test and watch it fail. The third step is to get that test to pass by implementing some functional code. The fourth step in the cycle is to refactor: to go back and improve the readability of the existing functional code without changing the existing functionality. One of the only ways to ensure you haven't changed the functionality is to have a complete unit test suite. If the process of changing the code changes the functionality, then it's not refactoring—that's what we call adding new or unplanned features!

![](img/320cd084e0bdaf97366e27906718bb67_22_0.png)

Figure 2.2: Each repetition of the TDD cycle takes from five to ten minutes.

After you perform any refactoring, you can rerun your test to make sure it's still passing and then start the process all over again.

One principle of refactoring is to follow the Don't Repeat Yourself (DRY) principle. DRY (coined by Dave Thomas and Andy Hunt in *The Pragmatic Programmer* [HT00]) reminds us to find duplicate code or simpler ways of expressing the intent of the code. We'll cover refactoring thoroughly in this book, but our first exposure will be in Section 5.2, *Testing Authorization*, on page 105. Applying DRY helps us write more readable and maintainable code, but without a full suite of passing unit tests, refactoring is highly dangerous.

Before we can see TDD in action, we're going to need to install NUnit, an open source unit testing framework for .NET.

### Joe Asks...

### How Do I Justify TDD to My Project Manager?

Microsoft recently published a study quantifying the positive effects of using TDD.* The study shows that bugs and defects are reduced from 40 to 90 percent. If your project manager cares about a low bug count and wants empirical data, sharing this study with the person could help. The other interesting fact about the study is that Microsoft found that development time increased between 15 and 35 percent. Although this might seem like a lot, think about the cost of cycling back and fixing bugs, not to mention frustrating your customer. Remember, every time customers find a defect, it affects their overall confidence in your application.

The other major selling point for TDD from a management perspective is it naturally increases your software's flexibility. A codebase that has used TDD has a more decoupled architecture and a comprehensive automated test suite. For these reasons, adding new features is easier.

Finally, since management is often concerned with identifying and mitigating risks, TDD can be a godsend. Since TDD generally produces higher-quality code with fewer defects, it follows that it also reduces project risk.

* http://research.microsoft.com/en-us/projects/em/nagappan_tdd.pdf

## Installing NUnit

NUnit is one of the most popular testing frameworks used in .NET. It uses C# attributes to demarcate unit tests and a variety of simple assertion commands to make your tests fail and then pass.

NUnit is not the only test framework you can use for MVC. Visual Studio Unit Testing Framework, mbUnit,⁴ and xUnit⁵ are all acceptable alternatives. This book uses NUnit syntax, but translating the tests into a different .NET testing framework is fairly straightforward.

4. mbUnit is unit testing framework, available at http://www.mbunit.com/.
5. xUnit is an alternative to NUnit written by one of the original authors of NUnit, Jim Newkirk, available at http://xunit.codeplex.com/.
