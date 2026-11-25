
- [17] What is "look-ahead"?
- [18] What does putback() do and why is it useful?
- [19] Why is the remainder (modulus) operation, %, difficult to implement in the term()?
- [20] What do we use the two data members of the Token class for?
- [21] Why do we (sometimes) split a class's members into private and public members?
- [22] What happens in the Token_stream class when there is a token in the buffer and the get() function is called?
- [23] Why were the ':' and 'q' characters added to the switch-statement in the get() function of the Token_stream class?
- [24] When should we start testing our program?
- [25] What is a "user-defined type"? Why would we want one?
- [26] What is the interface to a C++ "user-defined type"?
- [27] Why do we want to rely on libraries of code?

## Terms

| analysis | grammar | prototype | class |
|---|---|---|---|
| implementation | pseudo code | class member | interface |
| public | data member | member function | syntax analyzer |
| design | parser | token | divide by zero |
| private | use case | token stream | look-ahead |

## Exercises

- [1] If you haven't already, do the TRY THIS exercises from this chapter.
- [2] Add the ability to use {} as well as () in the program, so that {(4+5)+6} / (3+4) will be a valid expression.
- [3] Add a factorial operator: use a symbol ! operator to represent "factorial." For example, the expression 7! means 7 · 6 · 5 · 4 · 3 · 2 · 1. Make ! bind tighter than * and /; that is, 7+8! means 7+(8!) rather than (7+8)!. Begin by modifying the grammar to account for a higher-level operator. To agree with the standard mathematical definition of factorial, let 0! evaluate to 1. Hint: The calculator functions deal with doubles, but factorial is defined only for ints, so just for x!, assign the x to an int and calculate the factorial of that int.
- [4] Define a class Name_value that holds a string and a value. Rework exercise 20 in Chapter 3 to use a vector<Name_value> instead of two vectors.
- [5] Write a grammar for bitwise logical expressions. A bitwise logical expression is much like an arithmetic expression except that the operations are ! (not), ~ (complement), & (and), | (or), and ^ (exclusive or). Each operator does its operation to each bit of its integer operands (see PPP2 §25.5). ! and ~ are prefix unary operators. ^ binds tighter than + (just as * binds tighter than +) so that x|y^z means x|(y^z) rather than (x|y)^z. The & operator binds tighter than ^ so that x&y^z means x&(y^z).
- [6] Redo the "Bulls and Cows" game from exercise 12 in Chapter 4 to use four letters rather than four digits.

- [7] Write a program that reads digits and composes them into integers. For example, 123 is read as the characters 1, 2, and 3. The program should output 123 is 1 hundred and 2 tens and 3 ones. The number should be output as an int value. Handle numbers with one, two, three, or four digits. Hint: To get the integer value 5 from the character '5' subtract '0', that is, '5'-'0'==5.

- [8] A permutation is an ordered subset of a set. For example, say you wanted to pick a combination to a vault. There are 60 possible numbers, and you need three different numbers for the combination. There are P(60,3) permutations for the combination, where P is defined by the formula P(a, b) = (a!)/((a - b)!) where ! is used as a suffix factorial operator. For example, 4! is 4*3*2*1.

Combinations are similar to permutations, except that the order of the objects doesn't matter. For example, if you were making a "banana split" sundae and wished to use three different flavors of ice cream out of five that you had, you probably wouldn't care if you put a scoop of vanilla at the beginning or the end or the serving dish. The formula for combinations is C(a, b) = (P(a, b))/(b!)

Design a program that asks users for two numbers, asks them whether they want to calculate permutations or combinations, and prints out the result. This will have several parts. Do an analysis of the above requirements. Write exactly what the program will have to do. Then, go into the design phase. Write pseudo code for the program and break it into sub-components. This program should have error checking. Make sure that all erroneous inputs will generate good error messages.

## Postscript

Making sense of input is one of the fundamental programming activities. Every program somehow faces that problem. Making sense of something directly produced by a human is among the hardest problems. For example, many aspects of voice recognition are still research problems. Simple variations of this problem, such as our calculator, cope by using a grammar to define the input.

## Completing a Program

> Keep it simple:
> as simple as possible,
> but no simpler.
> – Albert Einstein

Writing a program involves gradually refining our ideas of what we want to do and how we want to express it. In Chapter 5, we produced the initial working version of a calculator program. Here, we’ll refine it. Completing the program – that is, making it fit for users and maintainers – involves improving the user interface, doing some serious work on error handling, adding a few useful features, and restructuring the code for ease of understanding and modification.

- §6.1 Introduction
- §6.2 Input and output
- §6.3 Error handling
- §6.4 Negative numbers
- §6.5 Remainder: %
- §6.6 Cleaning up the code
- Symbolic constants. Use of functions. Code layout. Commenting
- §6.7 Recovering from errors
- §6.8 Variables
- Variables and definitions. Introducing names. Predefined names. Are we there yet?

### 6.1 Introduction

When your program first starts running “reasonably,” you’re probably about halfway finished. For a large program or a program that could do harm if it misbehaved, you will be nowhere near halfway finished. Once the program “basically works,” the real fun begins! That’s when we have enough working code to experiment with ideas.

In this chapter, we will guide you through the considerations a professional programmer might have trying to improve the calculator from Chapter 5. Note that the questions asked about the program and the issues considered here are far more interesting than the calculator itself. What we do is to give an example of how real programs evolve under the pressure of requirements and constraints and of how a programmer can gradually improve code.

### 6.2 Input and output

If you look back to the beginning of Chapter 5, you’ll find that we decided to prompt the user with

- Expression:
- and to report back answers with
- Result:

In the heat of getting the program to run, we forgot all about that. That’s pretty typical. We can’t think of everything all the time, so when we stop to reflect, we find that we have forgotten something or other.

For some programming tasks, the initial requirements cannot be changed. That’s usually too rigid a policy and leads to programs that are unnecessarily poor solutions to the problems that they are written to solve. So, let’s consider what we would do, assuming that we can change the specification of what exactly the program should do. Do we really want the program to write Expression: and Result:? How would we know? Just “thinking” rarely helps. We have to try and see what works best.

```
2+3;5+7;2+9;
```

currently gives

```
= 5
= 35
= 11
```

If we used Expression: and Result:, we’d get

```
Expression: 2+3; 5+7; 2+9;
Result: 5
Expression: Result: 35
Expression: Result: 11
Expression:
```

We are sure that some people will like one style and others will like the other. In such cases, we can consider giving people a choice, but for this simple calculator that would be overkill, so we must decide. We think that writing Expression: and Result: is a bit too “heavy” and distracting.

Using those, the actual expressions and results are only a minor part of what appears on the screen, and since expressions and results are what matter, nothing should distract from them. On the other hand, unless we somehow separate what the user types from what the computer outputs, the result can be confusing. During initial debugging, we added = as a result indicator. We would also like a short “prompt” to indicate that the program wants input. The > character is often used as a prompt:

```
> 2+3;
= 5
> 5-7;
= 35
>
```

This looks much better, and we can get it by a minor change to the main loop of main():

```
double val = 0;
while (cin) {
    cout << " > ";        // print prompt
    Token t = ts.get();
    if (t.kind == 'q') break;
    if (t.kind == ';')
        cout << " = " << val << '\n';  // print result
    else
        ts.putback(t);
    val = expression();
}
```

Unfortunately, the result of putting several expressions on a line is still messy:

```
> 2+3; 5-7; 2+9;
= 5
> = 35
> = 11
>
```

The basic problem is that we didn’t think of multiple expressions on a line when we started out (at least we pretended not to). What we want is

```
> 2+3; 5-7; 2+9;
= 5
= 35
= 11
>
```

This looks right, but unfortunately there is no really obvious way of achieving it. We first looked at main(). Is there a way to write out > only if it is not immediately followed by a =? We cannot know! We need to Token before the get(), but we do not know if get() actually reads new characters or simply gives us a Token from characters that it had already read from the keyboard. In other words, we would have to mess with Token_stream to make this final improvement.

For now, we decide that what we have is good enough. If we find that we have to modify Token_stream, we’ll revisit this decision. However, it is unwise to make major structural changes to gain a minor advantage, and we haven’t yet thoroughly tested the calculator.
