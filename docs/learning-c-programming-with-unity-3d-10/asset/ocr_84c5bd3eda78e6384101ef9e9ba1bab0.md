Software applications designed to deal with particularly huge numbers tend to work more slowly as they need to run with the same limitations but instead perform operations on the first part of a number and then another operation on the second half of a number. This process can be repeated as many times as necessary if the number is even bigger. Scientific computing often does this and they have special number types to compensate. There are some additional number types, as well as other data types that aren't We'll leave the other data types for later (Section 5.3.4). The operators we're dealing with here are mainly for numbers.

Next up is the multiply operator (*). All of the limitations that apply to the divide operator apply to the multiply operator as well. One important thing to consider here is that multiplication is technically faster than division. Therefore, in cases where you want to do 1000/4, the computer is going to be faster if you use 1000 * 0.25 instead.

This difference is a result of how the computer's hardware was designed. To be honest, modern CPUs are so much faster than they used to be, so using a / versus a * will usually make no noticeable difference. Old school programmers will beg to differ, but today we're not going to need to worry about this technically, though I feel every classically trained programmer wants to scratch out my eyes right now. Last up is the %, which in programming is called modulo, not percent as you might have guessed. This operator is used in what is sometimes called clock math. An analog clock has 12 hours around it. Therefore, a clock's hours can be considered %12, or modulo twelve, as a computer might say. To use this operator, consider what happens when you count 13 hours on a 12 hour clock and want to know where the hour hand will be on the 13th hour. This can be calculated by using the following term: 13%12; this operation produces the value 1 when calculated. Modulo is far easier to observe in operation than it is to describe.

The output from the code below here repeats from 0 to 11 repeatedly. Clocks don't start at 0, but computers do. Therefore, even though i is not being reset and continues to increase in value. On each update i is not being reset to 0, instead it continues to increment until you stop the game. A programmer would say "int i mod twelve" to describe i%12 shown here.

```
```csharp
int i = 1;
void Update ()
{
    int mod12 = i % 12;
    Debug.Log(i + " mod12 = " + mod12);
    i++;
}
```
```

Programmers are particular about their vocabulary and syntax, so it's best to understand how to think and talk like one. Programmers will usually assume you already know something like this, but it is worthwhile elaborating on the topic. Compilers, however, don't all think in the same way. Therefore, if you're curious and feel like learning other programming languages in the future, you might find that other languages will behave differently.

# 4.7.1.2 Operator Evaluation

As we saw before with 1 + 3 * 7 you may end up with different results, depending on the order in which we evaluated our numbers. To prevent any human misinterpretation of a calculation you can reduce the preceding numbers to 4 * 7 or 1 + 21. To make our intent clear we can use parentheses.

To gain control, we use the open parenthesis and close parenthesis to change the order of evaluation. For example, we can do this: 1 – 2 – (3 + 4). This turns into 1 – 2 – 7, a whole different result: -1 – 7 yields -8. A simple change in the order of operation can result in a completely different number when evaluated. This sort of thing becomes more important once we start shooting at zombies and dealing out damage. Some monsters might have thicker skin, and you'll want to reduce the damage done by a specific amount based on where he was shot.