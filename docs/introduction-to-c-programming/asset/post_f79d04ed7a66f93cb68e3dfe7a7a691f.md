
## forLoopEx5.cpp

```cpp
// for loop Example 5 - nested loops

#include <iostream>

int main () {
  int outer, inner;

  for (outer=5; outer <= 10; outer++) {
    for (inner=3; inner >= 1; inner--) {
      cout << inner << " " << outer << " "
           << inner + outer << endl;
    }
  }

  return 0;
}
```

Another use of nested loops is to build a table of information, such as an addition table. Here's a version of the classic addition table using a pair of nested `for` loops. Notice how a separate `endl` is written after the processing of the inner loop—this is what makes the output look like a normal row/col table. A programming technique is also used to help make the columns all align evenly.

## forLoopEx6.cpp

```cpp
// for loop Example 6 - Addition Table

#include <iostream>

int main () {
  int rows, cols, sum;

  for (rows=0; rows < 10; rows++) {
    for (cols=0; cols < 10; cols++) {
      sum = rows + cols;
      if (sum < 10) cout << " ";
      cout << sum << " ";
    }
    cout << endl;
  }

  return 0;
}
```

This example draws a simple graph of the cosine curve using a nested for loop. The nested loop is used to move the marker over a sufficient number of spaces to help us visualize the graph of the values. Note that the <cmath> library is added to gain access to the cos (cosine) math function.

## forLoopEx7.cpp

```cpp
// for loop Example 7 - Simple Cosine Graph

#include <iostream>
#include <cmath>

int main ()
{
    double range, value;
    int offset, sp;

    for (range=0.0; range <= 20.0; range += 0.5) {
        value = cos(range); // calculate value

        // convert decimal value into integer to use
        // as number of blanks to display
        offset = (value + 1.0) * 15.0;

        // display the indicated number of blanks
        for (sp=0; sp < offset; sp++)
            cout << " ";

        // display the marker for the graph
        cout << "*" << endl;
    }

    return 0;
}
```

As mentioned in a previous example, using floating point values as loop counters can cause problems because of floating point round-off errors when repetitive operations are performed. This example is a rewrite of the last program, this time using an integer counter for the loop.

## forLoopEx8.cpp

```cpp
// for loop Example 8 - Simple Cosine Graph (Rewrite)
#include <iostream>
#include <cmath>

int main () {
    double range, value;
    int count, offset, sp;

    range = 0.0;
    for (count = 1; count <= 40; count++) {
        value = cos(range); // calculate value

        // convert decimal value into integer to use
        // as number of blanks to display
        offset = (value + 1.0) * 15.0;

        // display the indicated number of blanks
        for (sp=0; sp < offset; sp++)
            cout << " ";

        // display the marker for the graph
        cout << "*" << endl;

        range += 0.5;
    }

    return 0;
}
```

This example is a rewrite of the hour:minute clock display nested loop example from earlier in the notes. This time the simplified syntax of the `for` is used.

## forLoopEx9.cpp

```cpp
// for loop Example 9 - hour:minute clock display

#include <iostream>

int main () {
    int hour, minute;
    for (hour=0; hour < 12; hour++)
        for (minute=0; minute < 60; minute++) {
            if (hour < 10) cout << "0";
            cout << hour << ":";
            if (minute < 10) cout << "0";
            cout << minute << endl;
        }
    return 0;
}
```

## Possible modifications to this sample program that you can try as separate exercises:

- Write a `for` loop that will display the values -5 to 5, incrementing by 1 each time.
- Write a `for` loop that will display the values 10 to 30, incrementing by 2 each time.
- Write a `for` loop that will display the values 5 to -5, decrementing by 1 each time.
- Write a `for` loop that will display the values 30 to 10, decrementing by 2 each time.
- Write a `for` loop that will display the values -5 to 4, incrementing by 3 each time.
- Write a `for` loop that will display the values 10 to 30, incrementing by 5 each time.
- Write a `for` loop that will display the floating point values 1.0 to 2.0, incrementing by 0.1 each time through the loop.
- Prompt and accept from the user the number of stars (*) he would like to display, and then display that number of stars using a `for` loop.
- Write a `for` loop that will count down from 10 down to 0, and then display the message "Liftoff!"
- Write a `for` loop that will prompt the user to enter five floating point values. After the numbers have been entered, display their sum and their average (remember that adding the values can occur inside the loop).
- Rewrite the addition table example above so that a legend row and column are added so it is clear as to what each row and column represents.
- Rewrite the addition table example above so it displays a multiplication table rather than an addition table.
- Rewrite the cosine graph example above so it displays the sine graph instead.
- Rewrite the cosine graph example above so that the user is first prompted for the initial, final, and increment values to be used for the display of the graph.
- Rewrite the example so it uses three loops to properly display the `hour:minute:second` display for a twelve-hour period.
- Write a program that will prompt the user to enter an hour in the range of 0 to 5, and a minute in the range of 0 to 59 (use `do-while` loops to verify the user's input), and then use nested `for` loops to count down from that time, one minute at a time, until there are 0 hours and 0 minutes.

## Section 6 - Strings

### Introduction to C Strings

A string is a series of characters that are combined to represent a name or any other value that requires more than one character to define it.

The process of manipulating string data is not inherently understood by most people, like mathematically manipulating numbers is.

We've learned since elementary school how to perform common mathematical operations, such as addition, subtraction, multiplication, and division.

Even less common operations (such as logarithms and trigonometry) are often studied and understood. Most people, however, do not fully understand the process of working with strings, such as text-based data. We understand intuitively (such as picking out words in a block of text), but we don't think about the actual process our brains use to do this.

Just like with numbers, there are common operations that we perform on string (text) data. Below is a list of the common operations:

- Determine the length of a string (the number of characters currently stored in the string).
- Look at the value of individual characters in a string.
- Look at a sequence of characters inside a string (commonly referred to as a *substring*).
- Combine two or more strings to form a new string (*concatenation*).
- Determine if a certain sequence of characters exists in a string
- Compare the lengths of two strings to see if one is shorter, longer, or the same as the other.
- Compare the values of two strings to see if one is *lexically* (alphabetically) smaller, larger, or the same as the other (character *sorting*).

We also define certain classifications of characters, such as:

- uppercase letters ( 'A' through 'Z' )
- lowercase letters ( 'a' through 'z' )
- punctuation characters ( '.', ',', ':', ';', '!', '-', '?', "'", '"', '~' )
- white-space ( ' ' space, `'\t'` tab, `'\n'` newline )

### Review of String Terminology

**Character** A single character, represented in C with the type `char`, and the constant notation using single quotation marks, e.g., 'A'.

**String** A series of characters, such as someone's name, or a word, represented in C with the type `string`, and the constant notation using double quotation marks, e.g., "C Programming".

**Concatenation** (con-cat-e-na-tion) Placing two or more strings adjacent to form a new string consisting of the contents of both. Combining two strings in this way is commonly referred to as *concatenating* the strings.

**Contiguous** Having a common boundary or edge; touching; adjacent; side-by-side. When two strings have been *concatenated*, they are said to be *contiguous*. Character elements in a string in C are stored *contiguously* in memory; that is, they are stored in consecutive memory locations.

**Lexical Order** The order in which strings are normally sorted. The term *lexical* comes from *lexicon*, which means dictionary. Lexical order is the same order that words appear in a dictionary: words starting with A first, then B, etc.
