
```java
inputMessage = "Program to convert uppercase "
+ "letters to their corresponding "
+ "telephone digits.\n"
+ "To stop the program enter #.\n"
+ "Enter a letter:"; //Line 5
inputString =
JOptionPane.showInputDialog(inputMessage); //Line 6
letter = inputString.charAt(0); //Line 7
while (letter != '#') //Line 8
{
outputMessage = "The letter you entered is: "
+ letter + "\n"
+ "The corresponding telephone "
+ "digit is: "; //Line 9
if (letter >= 'A' && letter <= 'Z') //Line 10
{
switch (letter) //Line 11
{
case 'A':
case 'B':
case 'C':
outputMessage = outputMessage
+ "2"; //Line 12
break; //Line 13
case 'D':
case 'E':
case 'F':
outputMessage = outputMessage
+ "3"; //Line 14
break; //Line 15
case 'G':
case 'H':
case 'I':
outputMessage = outputMessage
+ "4"; //Line 16
break; //Line 17
case 'J':
case 'K':
case 'L':
outputMessage = outputMessage
+ "5"; //Line 18
break; //Line 19
case 'M':
case 'N':
case 'O':
    outputMessage = outputMessage
        + "6";            //Line 20
    break;                //Line 21

case 'P':
case 'Q':
case 'R':
case 'S':
    outputMessage = outputMessage
        + "7";            //Line 22
    break;                //Line 23

case 'T':
case 'U':
case 'V':
    outputMessage = outputMessage
        + "8";            //Line 24
    break;                //Line 25

case 'W':
case 'X':
case 'Y':
case 'Z':
    outputMessage = outputMessage
        + "9";            //Line 26
}                         //Line 27
else
    outputMessage = outputMessage
        + "Invalid input";//Line 28

JOptionPane.showMessageDialog(null, outputMessage,
    "Telephone Digit",
    JOptionPane.PLAIN_MESSAGE); //Line 29

inputMessage = "Enter another uppercase letter "
    + "to find its corresponding "
    + "telephone digit.\n"
    + "To stop the program enter #.\n"
    + "To enter a letter:";   //Line 30

inputString =
    JOptionPane.showInputDialog(inputMessage); //Line 31
letter = inputString.charAt(0);                //Line 32
}//end while

System.exit(0);                                //Line 33
}
```

## Sample Run: (Figure 5-2 shows the sample run.)

![](img/385f0ac1812333f7bf8ea10e955cbe13_299_0.png)

FIGURE 5-2 Sample run of TelephoneDigitProgram

The program in Example 5-5 works as follows: The statements in Lines 1 through 4 declare the appropriate variables. The statement in Line 5 creates the appropriate string to be included in the input dialog box. The statement in Line 6 displays the input dialog box informing the user what to do. This statement also retrieves the string entered by the user and assigns the string to the object inputString. (Notice that even though the user enters a single letter, it is still treated as a string.) The statement in Line 7 retrieves the letter from inputString and stores it in letter. The expression in the while statement in Line 8 checks that the letter is not #. If the letter entered by the user is not #, the body of the while loop executes. The statement in Line 9 creates the appropriate string to be displayed in the output dialog box.

The if statement in Line 10 checks whether the letter entered by the user is uppercase. If the letter entered by the user is uppercase, the logical expression in the if statement (in Line 10) evaluates to `true` and the `switch` statement executes, which determines the appropriate telephone digit and appends the telephone digit to `outputMessage` (see the statements in Lines 11 through 26). If the letter entered by the user is not uppercase, the `else` statement (in Line 27) executes and the statement in Line 28 appends the string "Invalid input." to `outputMessage`. The statement in Line 29 displays the output dialog box showing the result of the input.

Once the current letter is processed, the statement in Line 30 creates the message string, and the statement in Line 31 displays the input dialog box informing the user what to do next. The statement in Line 32 copies the letter entered by the user into `letter`. (Note that the statement in Line 30 is similar to the statement in Line 5, and that the statements in Lines 31 and 32 are the same as the statements in Lines 6 and 7.) After the statement in Line 32 (at the end of the `while` loop) executes, the control goes back to the top of the `while` loop and the same process begins again. When the user enters `#`, the program terminates.

> In the program in Example 5-5, you can write the statements between Lines 10 and 28 using just a `switch` structure, that is, without the `if` in Line 10 and the `else` in Line 27. (See Programming Exercise 3 at the end of this chapter.)

### Flag-Controlled while Loops

A **flag-controlled** `while` loop uses a `boolean` variable to control the loop. Suppose `found` is a `boolean` variable. The flag-controlled `while` loop takes the following form:

```
found = false; //initialize the loop control variable
while (!found) //test the loop control variable
{
.
.
.
if (logical expression)
found = true; //update the loop control variable
.
.
.
}
```

The variable, such as `found`, which is used to control the execution of the `while` loop, is called a **flag variable**.

## EXAMPLE 5-6 GUESSING THE NUMBER GAME

The following program randomly generates an integer greater than or equal to 0 and less than 100. The program then prompts the user to guess the number. If the user guesses the number correctly, the program outputs an appropriate message. Otherwise, the program checks whether the guessed number is less than the random number. If the guessed number is less than the random number generated by the program, the program outputs the message, “Your guess is lower than the number”; otherwise, the program outputs the message, “Your guess is higher than the number”. The program then prompts the user to enter another number. The user is prompted to guess the random number until the user enters the correct number.

The program uses the method random of the class Math to generate a random number. To be specific, the expression:

```
Math.random()
```

returns a value of type double greater than or equal to 0.0 and less than 1.0. To convert it to an integer greater than or equal to 0 and less than 100, the program uses the following expression:

```
(int) (Math.random() * 100);
```

Furthermore, the program uses the boolean variable done to control the loop. The boolean variable done is initialized to false. It is set to true when the user guesses the correct number.

```
//Flag-controlled while loop.
//Guessing the number game.
import java.util.*;
public class FlagControlledLoop
{
   static Scanner console = new Scanner(System.in);
   public static void main(String[] args)
   {
      //declare the variables
      int num; //variable to store the random number
      int guess; //variable to store the number
      //guessed by the user
      boolean done; //boolean variable to control the loop
      num = (int) (Math.random() * 100); //Line 1
      done = false; //Line 2
      while (!done) //Line 3
      { //Line 4
System.out.print ("Enter an integer greater"
                      + " than or equal to 0 and "
                      + "less than 100: ");       //Line 5
guess = console.nextInt();                    //Line 6
System.out.println();                         //Line 7
if (guess == num)                             //Line 8
{                                             //Line 9
   System.out.println("You guessed the "      //Line 10
                      + "correct number.");    //Line 11
   done = true;                                //Line 12
}                                             //Line 13
else if (guess < num)                         //Line 13
{
   System.out.println("Your guess is "        //Line 14
                      + "lower than the number."
                      + " Guess again!");
}                                             //Line 14
else                                          //Line 15
   System.out.println("Your guess is "        //Line 16
                      + "higher than the number."
                      + " Guess again!");
} //end while                                 //Line 17
}                                             //Line 18
}
```

Sample Runs: (In the following sample run, the user input is shaded.)

Enter an integer greater than or equal to 0 and less than 100: 25
Your guess is higher than the number.
Guess again!

Enter an integer greater than or equal to 0 and less than 100: 5
Your guess is lower than the number.
Guess again!

Enter an integer greater than or equal to 0 and less than 100: 10
Your guess is higher than the number.
Guess again!

Enter an integer greater than or equal to 0 and less than 100: 8
Your guess is higher than the number.
Guess again!

Enter an integer greater than or equal to 0 and less than 100: 6
Your guess is lower than the number.
Guess again!

Enter an integer greater than or equal to 0 and less than 100: 7
You guessed the correct number.

The preceding program works as follows: The statement in Line 1 creates an integer greater than or equal to 0 and less than 100 and stores this number in the variable num.
