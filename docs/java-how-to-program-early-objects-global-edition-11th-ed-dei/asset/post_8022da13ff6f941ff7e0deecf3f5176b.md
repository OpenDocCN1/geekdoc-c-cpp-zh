
```java
// Fig. 7.8: StudentPoll.java
// Poll analysis program.

public class StudentPoll {
   public static void main(String[] args) {
      // student response array (more typically, input at runtime)
      int[] responses = { 1, 2, 5, 4, 3, 5, 2, 1, 3, 3, 1, 4, 3, 3, 3, 2, 3, 3, 2, 14};
      int[] frequency = new int[6]; // array of frequency counters

      // for each answer, select responses element and use that value
      // as frequency index to determine element to increment
      for (int answer = 0; answer < responses.length; answer++) {
         try {
            ++frequency[responses[answer]];
         } // end try
         catch (ArrayIndexOutOfBoundsException e) { // invalid response value
            System.out.println(e); // invokes toString method
            System.out.printf(" responses[%d] = %d%n%n", answer, responses[answer]);
         } // end catch
      } // end for

      System.out.printf("%s%10s%n", "Rating", "Frequency");

      // output each array element's value
      for (int rating = 1; rating < frequency.length; rating++) {
         System.out.printf("%6d%10d%n", rating, frequency[rating]);
      } // end for
   } // end main
} // end class StudentPoll
```

java.lang.ArrayIndexOutOfBoundsException: 14
responses[19] = 14

| Rating | Frequency |
|--------|-----------|
| 1 | 3 |
| 2 | 4 |
| 3 | 8 |
| 4 | 2 |
| 5 | 2 |

Fig. 7.8 Poll analysis program.

## Summarizing the Results

The for statement (lines 13–22) reads the responses from the array responses one at a time and increments one of the counters frequency[1] to frequency[5]; we ignore frequency[0] because the survey responses are limited to the range 1–5. The key statement in the loop appears in line 15. This statement increments the appropriate frequency counter as determined by the value of responses[answer].

- When answer is 0, responses[answer] is the value of responses[0] (that is, 1—see line 8). So, frequency[responses[answer]] evaluates to frequency[1] and counter frequency[1] is incremented by one. To evaluate the expression, we begin with the value in the innermost set of brackets (answer, currently 0). The value of answer is plugged into the expression, and the next set of brackets (responses[answer]) is evaluated. That value is used as the index for the frequency array to determine which counter to increment (in this case, frequency[1]).

- The next time through the loop answer is 1, responses[answer] is the value of responses[1] (that is, 2—see line 8), so frequency[responses[answer]] is interpreted as frequency[2], causing frequency[2] to be incremented.

- When answer is 2, responses[answer] is the value of responses[2] (that is, 5—see line 8), so frequency[responses[answer]] is interpreted as frequency[5], causing frequency[5] to be incremented, and so on.

Regardless of the number of responses processed, only a six-element array (in which we ignore element zero) is required to summarize the results, because all the correct responses are from 1 to 5, and the index values for a six-element array are 0–5. In the program’s output, the Frequency column summarizes only 19 of the 20 values in the response array—the last element of the array contains an (intentionally) incorrect response that was not counted. Section 7.5 discusses what happens when the program in Fig. 7.8 encounters the invalid response (14) in the last element of array responses.

## 7.5 Exception Handling: Processing the Incorrect Response

An exception indicates a problem that occurs while a program executes. Exception handling helps you create fault-tolerant programs that can resolve (or handle) exceptions. In some cases, this allows a program to continue executing as if no problems were encountered. For example, the StudentPoll1 application still displays results (Fig. 7.8), even though one of the responses was out of range. More severe problems might prevent a program from continuing normal execution, instead requiring it to notify the user of the problem, then terminate. When the JVM or a method detects a problem, such as an invalid array index or an invalid method argument, it throws an exception—that is, an exception occurs. Methods in your own classes can also throw exceptions, as you’ll learn in Chapter 8.

### 7.5.1 The try Statement

To handle an exception, place any code that might throw an exception in a try statement (lines 14–21 of Fig. 7.8). The try block (lines 14–16) contains the code that might throw an exception, and the catch block (lines 17–21) contains the code that handles the exception if one occurs. You can have many catches to handle different types of exceptions that might be thrown in the corresponding try block. When line 15 correctly increments a frequency array element, lines 17–21 are ignored. The braces that delimit the bodies of the try and catch blocks are required.

### 7.5.2 Executing the catch Block

When the program encounters the invalid value 14 in the responses array, it attempts to add 1 to frequency[14], which is outside the bounds of the array—the frequency array has only six elements (with indexes 0–5). Because array bounds checking is performed at execution time, the JVM generates an exception—specifically line 15 throws an ArrayIndexOutOfBoundsException to notify the program of this problem. At this point the try block terminates and the catch block begins executing—if you declared any local variables in the try block, they’re now out of scope (and no longer exist), so they’re not accessible in the catch block.

The catch block declares an exception parameter (e) of type ArrayIndexOutOfBoundsException. The catch block can handle exceptions of the specified type. Inside the catch block, you can use the parameter’s identifier to interact with a caught exception object.

> **Error-Prevention Tip 7.1**
> When writing code to access an array element, ensure that the array index remains greater than or equal to 0 and less than the length of the array. This will prevent ArrayIndexOutOfBoundsExceptions if your program is correct.

> **Software Engineering Observation 7.1**
> Systems in industry that have undergone extensive testing are still likely to contain bugs. Our preference for industrial-strength systems is to catch and deal with runtime exceptions, such as ArrayIndexOutOfBoundsExceptions, to ensure that a system either stays up and running or degrades gracefully, and to inform the system’s developers of the problem.

### 7.5.3 toString Method of the Exception Parameter

When lines 17–21 catch the exception, the program displays a message indicating the problem that occurred. Line 18 implicitly calls the exception object’s toString method to get the error message that’s implicitly stored in the exception object and display it. Once the message is displayed in this example, the exception is considered handled and the program continues with the next statement after the catch block’s closing brace. In this example, the end of the for statement is reached (line 22), so the program continues with the increment of the control variable in line 13. We discuss exception handling again in Chapter 8, and more deeply in Chapter 11.

## 7.6 Case Study: Card Shuffling and Dealing Simulation

The examples in this chapter thus far have used arrays containing elements of primitive types. Recall from Section 7.2 that the elements of an array can be either primitive types or reference types. This section uses random-number generation and an array of reference-type elements, namely objects representing playing cards, to develop a class that simulates card shuffling and dealing. This class can then be used to implement applications that play specific card games. The exercises at the end of the chapter use the classes developed here to build a simple poker application.

We first develop class Card (Fig. 7.9), which represents a playing card that has a face (e.g., “Ace,” “Deuce,” “Three”, ..., “Jack,” “Queen,” “King”) and a suit (e.g., “Hearts,” “Diamonds,” “Clubs,” “Spades”). Next, we develop the DeckOfCards class (Fig. 7.10), which creates a deck of 52 playing cards in which each element is a Card object. We then build a test application (Fig. 7.11) that demonstrates class DeckOfCards’s card shuffling and dealing capabilities.
