# The first golden rule is:

Work on one part of a program at a time. Get it right and then go on to the next. Never work on many parts of a program at once!

As you learn to program you will probably get the chance to see some experienced programmers at work. One thing that you will notice is that they have to deal with many fewer errors from the compiler than you seem to. This is only natural, you are bound to make more mistakes as you learn. At the same time, though, the experienced programmers are doing some things that will make sure that they have as few errors as possible to find and correct.

An experienced programmer will compile the program many times before it is complete. Sometimes this will just be to check that the syntax of the program so far is correct, and other times this will be to quickly test some new function. An experienced programmer will never, ever, type in a complete program and then start to force it to compile. If you choose to adopt an approach like that you have made a very big mistake: you have chosen the best way to make sure that you waste time and get practice in correcting as many errors as possible. It is in the nature of programming that a simple error at the top of a program file (something as insignificant as a single semi-colon) can cause errors throughout the program. Remember the precision that we saw in the syntax diagrams of Java last time. If the compiler finds an error in a small area then this will be several hundred errors, but if the program is only ten lines long there will be far fewer. It is always best to find such errors in very small programs, before their effects become so big as to obscure the original cause. For one thing there are many fewer places for the error to hide!

You will come to need to compile your program just to check the syntax less and less as you gain more experience. As you are just starting out you should remember to compile your program, if only just to test the syntax, every time you add around twenty lines to it.

# The second golden rule is:

> If you have added twenty lines to your program, finish the part you are working on, compile it and check that your syntax is correct. Fix any errors before you carry on.

# Style

A particular aspect of programming is a programmer's style. Every programmer has a personal style in writing programs, something that is probably unique to each individual. It's much the same thing as handwriting; you can probably recognise your own handwriting even if you wrote something many years ago. A programmer can probably recognise a program that they wrote many years ago.

Any programmer would hope to be able to take a program that they had written many years previously and make changes to it. Many programs remain in use for a very long time and changes often have to be made many years after the program was first written. Of course sometimes the original programmer will not be available to make the changes. In this case a different programmer must be able to take the program, quickly understand it and then make the required changes. This is much more complicated to achieve if the program is written in a poor style. Poor style can make even the most useful program