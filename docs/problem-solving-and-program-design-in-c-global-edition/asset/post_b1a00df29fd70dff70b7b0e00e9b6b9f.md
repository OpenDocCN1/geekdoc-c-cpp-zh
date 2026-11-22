
So far, we have seen limited use of character data because most applications that process character data deal with a grouping of characters, a data structure called a *string*. Because C implements the string data structure using arrays of type `char`, we could not explore strings until we had a foundational understanding of arrays.

Strings are important in computer science because many computer applications are concerned with the manipulation of textual data rather than numerical data. Computer-based *word processing systems* enable a user to compose letters, term papers, newspaper articles, and even books at a computer instead of at a typewriter. Sorting the text in the computer's memory allows us to modify the text, check the spelling electronically, move whole paragraphs, and then print a fresh copy without mistakes or erasers.

Strings play an important role in science as well. The chemist works with elements and compounds whose names often combine alphabetic and numeric characters (e.g., C$_{12}$H$_{22}$O$_{11}$)—data easily represented by a string. Molecular biologists identify amino acids by name and map our DNA with strings of amino acid abbreviations. Many mathematicians, physicists, and engineers spend more time modeling our world with equations (strings of character and numeric data) than they do crunching numbers. In subsequent chapters, we will meet other representations of some of these concepts that are more easily manipulated than the string model; however, we will still need strings as the vehicle for communication between the computer system and the human user.

In the sections that follow, we will introduce some fundamental operations that can be performed on character data. We will investigate selected functions from the standard string and type libraries that provide most of C's facilities for working with character strings.

## 8.1 String Basics

We have already used string constants extensively in our earlier work. Indeed, every one of our calls to `scanf` or `printf` used a string constant as the first argument. Consider this call:

```c
printf("Average = %.2f", avg);
```

The first argument is the string constant `"Average = %.2f"`, a string of 14 characters. Notice that the blanks in the string are characters just as valid as those requiring ink! Like other constant values, a string constant can be associated with a symbolic name using the `#define` directive.

```c
#define ERR_PREFIX "****Error - "
#define INSUFF_DATA "Insufficient Data"
```

### Declaring and Initializing String Variables

As we mentioned earlier, a string in C is implemented as an array, so declaring a string variable is the same as declaring an array of type char. In

```c
char string_var[30];
```

the variable string_var will hold strings from 0 to 29 characters long. It is C's handling of this varying length characteristic that distinguishes the string data structure from other arrays. C permits initialization of string variables using a string constant as shown in the following declaration of str.

```c
char str[20] = "Initial value";
```

Let's look at str in memory after this declaration with initialization.

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 |
|-------|---|---|---|---|---|---|---|---|---|---|----|----|----|----|----|----|----|----|----|----|
| Value | I | n | i | t | i | a | l |   | v | a | l | u | e | \0 | ? | ? | ? | ? | ? |

The null character '\0' marks the end of a string in C.

Notice that str[13] contains the character '\0', the null character that marks the end of a string. Using this marker allows the string's length within the character array to vary from 0 to one less than the array's declared size. All of C's string-handling functions simply ignore whatever is stored in the cells following the null character. The following diagram shows str holding a string that is the longest it can represent—19 characters plus the null character.

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 |
|-------|---|---|---|---|---|---|---|---|---|---|----|----|----|----|----|----|----|----|----|----|
| Value | n | u | m | b | e | r | s |   | a | n | d |   | s | t | r | i | n | g | s | \0 |

### Arrays of Strings

Because one string is an array of characters, an array of strings is a two-dimensional array of characters in which each row is one string. The following are statements to declare an array to store up to 30 names, each of which is less than 25 characters long.

```c
#define NUM_PEOPLE 30
#define NAME_LEN 25
. . .
char names[NUM_PEOPLE][NAME_LEN];
```

We can initialize an array of strings at declaration in the following manner:

```c
char month[12][10] = { "January", "February", "March", "April",
       "May", "June", "July", "August",
       "September", "October", "November",
       "December" };
```

### Input/Output with printf and scanf

Both printf and scanf can handle string arguments as long as the placeholder %s is used in the format string:

```c
printf("Topic: %s\n", string_var);
```

The printf function, like other standard library functions that take string arguments, depends on finding a null character in the character array to mark the end of the string. If printf were passed a character array that contained no '\0', the function would first interpret the contents of each array element as a character and display it. Then printf would continue to display as characters the contents of memory locations following the array argument until it encountered a null character or until it attempted to access a memory cell that was not assigned to the program, causing a run-time error. When we write our own string-building functions, we must be sure that a null character is inserted at the end of every string. This inclusion of the null character is automatic for constant strings.

The %s placeholder in a printf format string can be used with a minimum field width as shown.

```c
printf ("****%8s****%3s****\n", "Short", "Strings");
```

The first string is displayed right-justified in a field of eight columns. The second string is longer than the specified field width, so the field is expanded to accommodate it exactly with no padding. We are more accustomed to seeing lists of strings printed left-justified rather than right-justified. Consider the two lists in Fig. 8.1.

Placing a minus sign prefix on a placeholder's field width causes left justification of the value displayed. If president is a string variable, repeated execution of this call to printf will produce a left-justified list.

```c
printf("%-20s\n", president);
```

### FIGURE 8.1
Right and Left Justification of Strings

| Right-Justified | Left-Justified |
| :--- | :--- |
| George Washington | George Washington |
| John Adams | John Adams |
| Thomas Jefferson | Thomas Jefferson |
| James Madison | James Madison |

The scanf function can be used for input of a string. However, when we call scanf with a string variable as an argument, we must remember that array output arguments are always passed to functions by sending the address of the initial array element. Therefore, we do not apply the address-of operator to a string argument passed to scanf or to any other function. In Fig. 8.2, we see a brief main function performing string I/O with scanf and printf. In this program, the user is expected to type in a string representing an academic department, an integer course code, a string abbreviation for the days of the week the course meets, and an integer that gives the meeting time of the class.

The approach `scanf` takes to string input is very similar to its processing of numeric input. As shown in Fig. 8.3, when it scans a string, `scanf` skips leading whitespace characters such as blanks, newlines, and tabs. Starting with the first nonwhitespace character, `scanf` copies the characters it encounters into successive memory cells of its character array argument. When it comes across a whitespace

### FIGURE 8.2
String Input/Output with scanf and printf

```c
#include <stdio.h>

#define STRING_LEN 10

int
main(void)
{
    char dept[STRING_LEN];
    int course_num;
    char days[STRING_LEN];
    int time;

    printf("Enter department code, course number, days and ");
    printf("time like this:\n> COSC 2060 MWF 1410\n> ");
    scanf("%s%d%s%d", dept, &course_num, days, &time);
    printf("%s %d meets %s at %d\n", dept, course_num, days, time);

    return (0);
}
```

```
Enter department code, course number, days and time like this:
> COSC 2060 MWF 1410
> MATH 1270 TR 800
MATH 1270 meets TR at 800
```
