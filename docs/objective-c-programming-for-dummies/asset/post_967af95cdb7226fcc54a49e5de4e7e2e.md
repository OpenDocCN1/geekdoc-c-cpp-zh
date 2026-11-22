
![](img/c8314d682c4965b9dbd970a67d5e0ed1_219_0.png)

Figure 8-5: Runtime error.

## Dealing with logic errors

When a program doesn't do what it is supposed to, people tend to blame the problem on the computer. “The computer gave me the wrong answer.” Well, computers are actually blameable creatures; they do what they are told to do, and they do that with a vengeance. If you were to tell a computer to go jump off a cliff, it would. It does exactly, and I mean exactly, what you tell it to do — over and over and over again. When you have a logic error, the problem is not that the computer didn’t do what you told it to, the problem is that it did. You just told it to do the wrong thing. Another possibility is that you may have forgotten to tell it to do something, like initialize an object for example. In Figure 8-6, everything looks fine — not a compiler error in sight (ignore the highlighted line for a second).

The problem is that the output looks a little screwy:

```
Converting 100.00 US dollars into foreign currency
leaves $1100.00
Converting 200.00 US dollars into foreign currency
leaves $1300.00
Charging 100.00 in foreign currency leaves $1175.00
Converting 100.00 US dollars into foreign currency
leaves $2100.00
Charging 100.00 in foreign currency leaves $1950.00
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_220_0.png)

Figure 8-6: My own money machine.

Think about this. I start with my $1,000 budget for Europe, and when I convert $100 (U.S. dollars) into foreign currency, I am left with $1,100. While this is a nice trick if you can do it, I doubt that is what really happened. (Somehow I don’t think I have invented a perpetual balance-increasing machine.)

Looking at the code that computes the balance (highlighted in Figure 8-5 and in bold here),

```
- (void) spendDollars: (NSNumber*) dollars {
    budget += [dollars doubleValue];
    NSLog(@"Converting %.2f US dollars into foreign currency"
    [self convertDollarsToEuros:dollars];
    NSLog(@"Leaves $%.2f", budget);
}
```

you can see that instead of subtracting the transaction amount from the balance (–=), I added it (+=). Wishful thinking I suppose, but regardless of the cause, what I have here is a logic error.

Another type of error also more or less falls into the logic error category — “typos.” This is when you send the wrong message to an object, or use the wrong instance variable, because the names are very similar and you simply mistype the message name or variable. Because of the similarity of names, the error can be pretty hard to spot because the code, at first glance, seems “right.”

![](img/c8314d682c4965b9dbd970a67d5e0ed1_221_0.png)

All three of these errors — syntax, runtime, and logic — are the bane of a programmer’s existence. But get used to it. Like death and taxes, they are something you can never escape. But what you can do is figure out how to deal with and dispatch them as quickly and efficiently as possible. To do that, you’ll call on one of the Xcode tools that comes with the SDK — the Debugger. Although the Debugger is no help with syntax errors, it is a veritable star when it comes to runtime errors and your trusty assistant when you need to hunt down logic errors.

## Using the Debugger

In Figure 8-7, I deliberately created a situation that gives me a runtime error. (Intentionally creating a runtime error may seem a bit bizarre, but this is for teaching purposes.)

As you can see from the highlighted code — lines 26 and 27 — I am going to divide by 0. If I had done something like /0, I would have gotten a compiler warning (which I could choose to ignore for teaching purposes). In this case, I fooled the compiler (it’s generally not a good idea to try to fool the compiler; it really has its best interests at heart). So the compiler thinks everything is fine, but at runtime, the processor is chugging along, executing its instructions, only to result in the unexpected program halt you see in Figure 8-8.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_221_1.png)

In Figure 8-8 the Debug Console shows a warning with some text that looks like: __NSCFNumber autoreleased with no pool in place. Don’t panic — this is a result of using the NSNumber initializer I introduced in Chapter 7, combined with the use of Automatic Reference Counting and the removal of some code in main in Chapter 4, which involved the Objective-C directive @autoreleasepool. This warning has to do with memory management, something I explain in Chapter 13.

How can the Debugger help me determine the source of a runtime error like this one? The next section gives you the details.

You can see that in Xcode’s Editor view in Figure 8-8, the offending instruction is highlighted and you see an arrow (you see it as green in Xcode) pointing to line 27 in the Editor view, and the error EXC_ARITHMETIC, listed on the right side. The Editor view has also changed, and the Xcode Debugger controllers are available to you in the Editor view. My Editor window automatically shows the Debug navigator, the Variables view, the Console view, and the Debug controllers bar whenever a program pauses, as I show you in Chapter 2. A crashing app is definitely a pause, so Xcode displays these views when it occurs.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_222_0.png)

Figure 8-7: About to divide by 0.

Activate/Deactivate Breakpoints

Method or function where the error occurred

![](img/c8314d682c4965b9dbd970a67d5e0ed1_222_1.png)

Step out of method or function

Step into method or function

Step over method or function

Show/Hide Debug area

Continuous execution

Figure 8-8: After dividing by 0.

Variables pane

Debug console

I explain most of these controls in the section “Using Breakpoints,” later in this chapter.

If you have any questions about what something does, just position the mouse pointer above the icon and a tooltip explains it.

In the Debug navigator pane of Figure 8-8, you can see the stack — a trace of the objects and methods that got you to where you are now.

In this case, you are in main, which is where you started.

Stacks can be very useful in complex applications. They can help you understand the path you took to get where you are. If you are tracking down a logic error, for example, seeing the path of messages from one object to another can be really helpful, especially if you didn’t expect the program to execute in that order.

Looking again at the Workspace window in Figure 8-8, you can see that the Editor view shows the source code and also highlights the instruction that caused the problem. In the left pane of the Debug area, you can see the program’s variables. (I show you how that can be useful in the section “Using Breakpoints,” later in this chapter.)

Examine the left pane of the Debug area. There you see a list of the program’s variables. I selected Local from the drop-down menu in the upper left of the pane and clicked the disclosure triangles next to europeanTransactions and euroBudget. These are what are known as local variables. These are the variables declared in methods and functions (such as main). In the next section, I also show you some instance variables.

As you debug a program error, the Variables pane is useful in a number of ways:

- ✓ Checking values: Because, in this case, I have a runtime error and the Debugger has pointed out the offending instruction, and because the offending instruction involves dividing by the variable i, it doesn’t take a rocket scientist to figure out that perhaps you need to look at the value of that variable. In this case, you can see in the Variable list that the value is 0. At this point, I have at least tracked down the immediate cause of the problem — division by 0.

I say immediate cause because in some cases, although not here, I might wonder how it got set to 0. (I show you how to watch the value of a variable in the next section, where I explain how to set a breakpoint. But for now, just know that using a breakpoint can stop the execution of your program at any point, and you can look back and see how you got to that point.)
