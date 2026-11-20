
## Chapter 5: Going Around in Circles (Or, Using Loops)

### In This Chapter

- The thrill of while loops
- The rapture of infinite loops
- The splendor of do loops
- The joy of validating input
- The wonder of for loops
- The ecstasy of nested loops

So far, all the programs in this book have started, run quickly through their main method, and then ended. If Dorothy from _The Wizard of Oz_ were using these programs, she'd probably say, "My programs come and go quickly around here!"

In this chapter, you find out how to write programs that don't come and go so quickly. They hang around by using _loops_, which let them execute the same statements more than once.

Loops are the key to writing one of the most common types of programs: programs that get input from the user, do something with it, get more input from the user and do something with that, and keep going this way until the user has had enough.

Put another way, loops are like the instructions on your shampoo: Lather. Rinse. Repeat.

![](img/a7a3ea72276c112c1453bb006c12f3e8_166_0.png)

Like `if` statements, loops rely on conditional expressions to tell them when to stop looping. Without conditional expressions, loops would go on forever, and your users would grow old watching them run. So if you haven't yet read Book II, Chapter 4, I suggest that you do so before continuing much further.

### Using Your Basic while Loop

The most basic of all looping statements in Java is while. The while statement creates a type of loop that’s called a _while loop_, which is simply a loop that executes continuously as long as some conditional expression evaluates to true. while loops are useful in all sorts of programming situations, so you use while loops a lot. (I tell you about other kinds of loops later in this chapter.)

### The while statement

The basic format of the while statement is this:

```
while (expression)
   statement
```

The while statement begins by evaluating the expression. If the expression is true, _statement_ is executed. Then the expression is evaluated again, and the whole process repeats. If the expression is false, statement is not executed, and the while loop ends.

Note that the statement part of the while loop can either be a single statement or a block of statements contained in a pair of braces. Loops that have just one statement aren’t very useful, so nearly all the while loops you code use a block of statements. (Well, okay, sometimes loops with a single statement are useful. It isn’t unheard of — just not all that common.)

### A counting loop

Here’s a simple program that uses a while loop to print the even numbers from 2 through 20 on the console:

```java
public class EvenCounter
{
   public static void main(String[] args)
   {
      int number = 2;
      while (number <= 20)
      {
         System.out.print(number + " ");
         number += 2;
      }
      System.out.println();
   }
}
```

If you run this program, the following output is displayed in the console window:

```
2 4 6 8 10 12 14 16 18 20
```

The conditional expression in this program's while statement is number <= 20. That means the loop repeats as long as the value of number is less than or equal to 20. The body of the loop consists of two statements. The first prints the value of number followed by a space to separate this number from the next one. Then the second statement adds 2 to number.

Figure 5-1 shows a flowchart for this program. This flowchart can help you visualize the basic decision-making process of a loop.

![](img/a7a3ea72276c112c1453bb006c12f3e8_168_0.png)

Figure 5-1: The flowchart for a while loop.

### Breaking Out of a Loop

In many programs, you need to set up a loop that has some kind of escape clause. Java's escape clause is the break statement. When a break statement is executed in a while loop, the loop ends immediately. Any remaining statements in the loop are ignored, and the next statement executed is the statement that follows the loop.

Suppose that you're afraid of the number 12. (I'm not a doctor, and I don't play one on TV, but I think the scientific name for this condition would be dodecaphobia.) You could modify the counting program shown in the preceding section so that when it gets to the number 12, it panics and aborts the loop.

```java
public class Dodecaphobia
{
    public static void main(String[] args)
    {
        int number = 2;
        while (number <= 20)
        {
            if (number == 12)
            {
                break;
                System.out.print(number + " ");
                number += 2;
            }
            System.out.println();
        }
    }
}
```

When you run this program, the following line is displayed on the console:

```
2 4 6 8 10
```

Whew! That was close. Almost got to 12 there.

### Looping Forever

One common form of loop is called an *infinite loop*. That's a loop that goes on for ever. You can create infinite loops many ways in Java (not all of them intentional), but the easiest is to just specify `true` for the while expression.

Here's an example:

```java
public class CountForever
{
    public static void main(String[] args)
    {
        int number = 2;
        while (true)
        {
            System.out.print(number + " ");
            number += 2;
        }
    }
}
```

If you run this program, your console window quickly fills up with numbers and just keeps going. That’s great if you really like even numbers, but eventually you’ll tire of this loop and want it to stop. You can stop an infinite loop in any of three ways:

- Turn off your computer.
- Hit your computer with an ax or other heavy object.
- Close the console window.

The last one is probably the one you want to go with.

![](img/a7a3ea72276c112c1453bb006c12f3e8_170_0.png)

Obviously, infinite loops are something you want to avoid in your programs. So whenever you use a while expression that’s always true, be sure to throw in a break statement to give your loop some way to terminate. You could use an infinite loop with a break statement in the Dodecaphobia program:

```java
public class Dodecaphobia2
{
   public static void main(String[] args)
   {
      int number = 2;
      while (true)
      {
         if (number == 12)
         {
            break;
            System.out.print(number + " ");
            number += 2;
         }
         System.out.println();
      }
   }
}
```

Here the loop looks as though it might go on forever, but the break statement panics out of the loop when it hits 12.

### Letting the user decide when to quit

It turns out that infinite loops are also useful when you want to let the user be in charge of when to stop the loop. Suppose that you don’t know what numbers a user is afraid of, so you want to count numbers until the user says to stop. Here is a program that does that:

```java
import java.util.Scanner;
public class NumberPhobia
{
   static Scanner sc = new Scanner(System.in);
   public static void main(String[] args)
   {
   int number = 2;
   String input;
   while (true)
   {
   System.out.println(number + " ");
   System.out.print
   ("Do you want to keep counting?"
   + " (Y or N) ");
   input = sc.next();
   if (input.equalsIgnoreCase("N"))
   break;
   number += 2;
   }
   System.out.println("\nWhew! That was close.\n");
   }
}
```

Here's some typical console output from this program, for a user who has octophobia:

```
2
Do you want to keep counting? (Y or N)y
4
Do you want to keep counting? (Y or N)y
6
Do you want to keep counting? (Y or N)n
Whew! That was close.
```

### Letting the user decide in another way

Another way to write a loop that a user can opt out of is to test the input string in the while condition. The only trick here is that you must first initialize the input string to the value that continues the loop. Otherwise, the loop doesn’t execute at all!

Here's a variation of the NumberPhobia program named NumberPhobia2 that uses this technique:

```java
import java.util.Scanner;

public class NumberPhobia2
{
 static Scanner sc = new Scanner(System.in);

 public static void main(String[] args)
 {
 int number = 2;
 String input = "Y";
 while (input.equalsIgnoreCase("Y"))
 {
 System.out.println(number + " ");
 System.out.print
```
