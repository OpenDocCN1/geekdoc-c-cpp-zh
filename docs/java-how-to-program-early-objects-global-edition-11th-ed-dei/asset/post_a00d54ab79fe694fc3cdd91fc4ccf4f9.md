
- d) Modify the simulator to use hexadecimal rather than integer values to represent SML instructions.

- e) Modify the simulator to allow output of a newline. This modification requires an additional SML instruction.

- f) Modify the simulator to process floating-point values in addition to integer values.

- g) Modify the simulator to handle string input. [Hint: Each Simpletron word can be divided into two groups, each holding a two-digit integer. Each two-digit integer represents the ASCII (see Appendix B) decimal equivalent of a character. Add a machine-language instruction that will input a string and store the string, beginning at a specific Simpletron memory location. The first half of the word at that location will be a count of the number of characters in the string (i.e., the length of the string). Each succeeding half-word contains one ASCII character expressed as two decimal digits. The machine-language instruction converts each character into its ASCII equivalent and assigns it to a half-word.]

- h) Modify the simulator to handle output of strings stored in the format of part (g). [Hint: Add a machine-language instruction that will display a string, beginning at a certain Simpletron memory location. The first half of the word at that location is a count of the number of characters in the string (i.e., the length of the string). Each succeeding half-word contains one ASCII character expressed as two decimal digits. The machine-language instruction checks the length and displays the string by translating each two-digit number into its equivalent character.]

### 7.39 (Enhanced GradeBook)
Modify the GradeBook class of Fig. 7.18 so that the constructor accepts as parameters the number of students and the number of exams, then builds an appropriately sized two-dimensional array, rather than receiving a preinitialized two-dimensional array as it does now. Set each element of the new two-dimensional array to -1 to indicate that no grade has been entered for that element. Add a setGrade method that sets one grade for a particular student on a particular exam. Modify GradeBookTest of Fig. 7.19 to input the number of students and number of exams for the GradeBook and to allow the instructor to enter one grade at a time.

## Making a Difference

### 7.40 (Polling)
The Internet and the web are enabling more people to network, join a cause, voice opinions, and so on. Recent presidential candidates have used the Internet intensively to get out their messages and raise money for their campaigns. In this exercise, you’ll write a simple polling program that allows users to rate five social-consciousness issues from 1 (least important) to 10 (most important). Pick five causes that are important to you (e.g., political issues, global environmental issues). Use a one-dimensional array topics (of type String) to store the five causes. To summarize the survey responses, use a 5-row, 10-column two-dimensional array responses (of type int), each row corresponding to an element in the topics array. When the program runs, it should ask the user to rate each issue. Have your friends and family respond to the survey. Then have the program display a summary of the results, including:

- a) A tabular report with the five topics down the left side and the 10 ratings across the top, listing in each column the number of ratings received for each topic.

- b) To the right of each row, show the average of the ratings for that issue.

- c) Which issue received the highest point total? Display both the issue and the point total.

- d) Which issue received the lowest point total? Display both the issue and the point total.

## Classes and Objects: A Deeper Look

![](img/4280821619cd5e3c795c4b5e26f298e0_381_0.png)

### Objectives

In this chapter you'll:

- See additional details of creating class declarations.
- Use the throw statement to indicate that a problem has occurred.
- Use keyword this in a constructor to call another constructor in the same class.
- Use static variables and methods.
- Import static members of a class.
- Use the enum type to create sets of constants with unique identifiers.
- Declare enum constants with parameters.
- Use BigDecimal for precise monetary calculations.

| 8.1 Introduction | 8.10 Garbage Collection |
| :--- | :--- |
| 8.2 Time Class Case Study | 8.11 static Class Members |
| 8.3 Controlling Access to Members | 8.12 static Import |
| 8.4 Referring to the Current Object's Members with the this Reference | 8.13 final Instance Variables |
| 8.5 Time Class Case Study: Overloaded Constructors | 8.14 Package Access |
| 8.6 Default and No-Argument Constructors | 8.15 Using BigDecimal for Precise Monetary Calculations |
| 8.7 Notes on Set and Get Methods | 8.16 (Optional) GUI and Graphics Case Study: Using Objects with Graphics |
| 8.8 Composition | 8.17 Wrap-Up |
| 8.9 enum Types | |

Summary Self-Review Exercise Answers to Self-Review Exercise Exercises Making a Difference

## 8.1 Introduction

We now take a deeper look at building classes, controlling access to members of a class and creating constructors. We show how to throw an exception to indicate that a problem has occurred—Section 7.5 discussed catching exceptions. We use the this keyword to enable one constructor to conveniently call another constructor of the same class. We discuss composition—a capability that allows a class to have references to objects of other classes as members. We reexamine the use of set and get methods. Recall that Section 6.10 introduced the basic enum type to declare a set of constants. In this chapter, we discuss the relationship between enum types and classes, demonstrating that an enum type, like a class, can be declared in its own file with constructors, methods and fields. The chapter also discusses static class members and final instance variables in detail. We show a special relationship between classes in the same package. Finally, we demonstrate how to use class BigDecimal to perform precise monetary calculations. Two additional types of classes—nested classes and anonymous inner classes—are discussed in detail in our later chapters on GUI, graphics and multimedia.

## 8.2 Time Class Case Study

Our first example consists of two classes—Time1 (Fig. 8.1) and Time1Test (Fig. 8.2). Class Time1 represents the time of day. Class Time1Test's main method creates one object of class Time1 and invokes its methods. The output of this program appears in Fig. 8.2.

### Time1 Class Declaration

Class Time1's private int instance variables hour, minute and second (Fig. 8.1, lines 5–7) represent the time in universal-time format (24-hour clock format in which hours are in the range 0–23, and minutes and seconds are each in the range 0–59). Time1 contains public methods setTime (lines 11–22), toUniversalString (lines 25–27) and toString (lines 30–34). These methods are also called the public services or the public interface that the class provides to its clients.

```
1 // Fig. 8.1: Time1.java
2 // Time1 class declaration maintains the time in 24-hour format.
3
4 public class Time1 {
5 private int hour; // 0 - 23
6 private int minute; // 0 - 59
7 private int second; // 0 - 59
8
9 // set a new time value using universal time; throw an
10 // exception if the hour, minute or second is invalid
11 public void setTime(int hour, int minute, int second) {
12 // validate hour, minute and second
13 if (hour < 0 || hour >= 24 || minute < 0 || minute >= 60 ||
14 second < 0 || second >= 60) {
15 throw new IllegalArgumentException(
16 "hour, minute and/or second was out of range");
17 }
18
19 this.hour = hour;
20 this.minute = minute;
21 this.second = second;
22 }
23
24 // convert to String in universal-time format (HH:MM:SS)
25 public String toUniversalString() {
26 return String.format("%02d:%02d:%02d", hour, minute,
27 second);
28 }
29
30 // convert to String in standard-time format (H:MM:SS AM or PM)
31 public String toString() {
32 return String.format("%d:%02d:%02d %s",
33 ((hour == 0 || hour == 12) ? 12 : hour % 12),
34 minute, second, (hour < 12 ? "AM" : "PM"));
35 }
}
```

Fig. 8.1 | Time1 class declaration maintains the time in 24-hour format.

### Default Constructor

In this example, class Time1 does not declare a constructor, so the compiler supplies a default constructor (as we discussed in Section 3.3.2). Each instance variable implicitly receives the default int value. Instance variables also can be initialized when they’re declared in the class body, using the same initialization syntax as with a local variable.

### Method setTime and Throwing Exceptions

Method setTime (lines 11–22) is a public method that declares three int parameters and uses them to set the time. Lines 13–14 test each argument to determine whether the value is outside the proper range. The hour value must be greater than or equal to 0 and less than 24, because universal-time format represents hours as integers from 0 to 23 (e.g., 1 PM is hour 13 and 11 PM is hour 23; midnight is hour 0 or noon is hour 12). Similarly, both minute and second values must be greater than or equal to 0 and less than 60. For values outside these ranges, setTime throws an exception of type IllegalArgumentException
