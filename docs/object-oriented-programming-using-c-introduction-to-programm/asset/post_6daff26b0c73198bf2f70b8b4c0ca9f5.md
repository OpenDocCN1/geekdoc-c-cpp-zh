
short program in Figure 5-29 that prompts a user for a name. After the user enters a name, the program echoes it. If the user types Mary and then presses the Enter key, the output is You entered Mary. However, if the user types Mary Ann and then presses the Enter key, the output also is You entered Mary, as shown in Figure 5-30.

```cpp
#include <iostream>
using namespace std;
int main()
{
   char name[10];
   cout << "Enter a name ";
   cin >> name;
   cout << "You entered " << name << endl;
   return 0;
}
```

### Figure 5-29 Program that reads a name

![](img/931ae0131a3043a96531f0f62c6ccd8c_214_0.png)

### Figure 5-30 Output of the program in Figure 5-29 when user enters Mary Ann

When the user types Mary Ann in the program in Figure 5-29, the cin statement accepts Mary into the string and leaves Ann as well as a character representing the Enter key waiting in an area called the input buffer. If the program contains a subsequent cin statement, then Ann is accepted and assigned to the string named in the second cin statement. So, one way you could accept both Mary and Ann is to provide two cin statements. However, with this change, the program would then be flawed for all the users with one-word names. For those users, the second cin would cause the program to appear to “stall”; it would be waiting for the second part of a name that the user did not have.

> In the application in Figure 5-29, if the user types a space as the first character before typing other letters, the statement would end, ignoring all the characters after the space. The output would appear to indicate the user entered nothing.

> Later in this chapter you will learn that using the string class eliminates many of the pitfalls that occur when using character arrays. However, the problem of data entry ending at whitespace is not cured by using the string class.

One way to accept multiple word names is to use the C++ getline() function. This function reads characters into an array up to a size limit, or until the newline character is encountered, whichever comes first. Figure 5-31 shows a sample program that uses getline() to store up to 10 characters in the name array. (See shaded statement.) The characters can include spaces, so, as you can see in Figure 5-32, a name containing a space is read in and stored correctly.

```cpp
#include<iostream>
using namespace std;
int main()
{
    const int SIZE = 10;
    char name[SIZE];
    cout << "Enter a name ";
    cin.getline(name, SIZE);
    cout << "You entered " << name << endl;
    return 0;
}
```

### Figure 5-31 Program that uses the getline() function

Note You will learn about functions in Chapter 6. For now, you can use getline() without understanding how it works internally.

![](img/931ae0131a3043a96531f0f62c6ccd8c_215_0.png)

### Figure 5-32 Sample execution of the program in Figure 5-31

## PITFALL: TRYING TO ASSIGN ONE STRING TO ANOTHER USING THE ASSIGNMENT OPERATOR

Another string-handling problem occurs when you attempt to assign one string to another. For example, suppose you have a string defined as char clubPresident[10] = "Eric"; and another string defined as char clubVicePresident[10] = "Danielle"; . If you want to assign the clubVicePresident name to the clubPresident name, you might suppose a statement like clubPresident = clubVicePresident; would be appropriate. This statement attempts to use the assignment operator (equal sign) that you use when assigning values to simple data types. The problem is that clubPresident and clubVicePresident are not simple variables. They are arrays, and array names are addresses. The C++ compiler, not the programmer, decides where program components are located. You cannot change the address of an array, which is what you are attempting to do by assigning a value to clubPresident. An array name can never appear on the left side of an assignment operator; in other words, it is not an lvalue. An array name is a constant and cannot be changed using an assignment operator.

To assign the name of the clubVicePresident to the clubPresident array, you must assign each character value in the clubVicePresident name to the corresponding character location in the clubPresident name. You can take three approaches to accomplish this. One is to assign each character, one by one, as in:

```
clubPresident[0] = clubVicePresident[0];
clubPresident[1] = clubVicePresident[1];
clubPresident[2] = clubVicePresident[2];
... and so on.
```

Of course, this is a tedious process. A more elegant approach is to provide a loop to assign the characters:

```
for (x = 0; x < 10; ++x)
    clubPresident[x] = clubVicePresident[x];
```

Although the looping solution correctly moves each character from the clubVicePresident string to the clubPresident string, and is a shorter solution than assigning each character individually, it is still not the easiest solution. Instead, you can use a built-in C++ function. Because programmers often want to store the contents of one string in another string, C++ designers provide a function that copies one string to another, relieving you of the responsibility of writing character-by-character loops each time you want to store one string in another. The function name is strcpy(). It takes the following form:

```
strcpy(destinationString, sourceString);
```

For example, strcpy(clubPresident, clubVicePresident); results in the vice president's name being copied to the clubPresident string.

#include <string.h>

Depending on your compiler, you might have to use the statement `#include <string>` or `#include <string.h>` at the top of your file to use the `strcpy()` function.

> You will learn more about how functions work in Chapter 8. For now, just accept that the strcpy() function works without understanding its inner workings.

> One way to remember the order of the destinationString and sourceString is that they are in the same order they would be in an assignment statement that uses the assignment operator (the single equal sign). That is, the receiving string is on the left.

## PITFALL: TRYING TO COMPARE STRINGS USING THE COMPARISON OPERATOR

A related string-handling problem occurs when you try to compare two strings. For example, if you want to determine whether clubPresident and clubVicePresident have the same value, it might seem natural to write a statement such as:

```
if (clubPresident == clubVicePresident)
    cout << "They are the same" << endl;
```

However, if you remember that clubPresident and clubVicePresident are array names, and therefore addresses, then you realize that the if statement is comparing only their memory addresses. Because clubPresident and clubVicePresident are two separate arrays, their addresses are never equal even though their contents can be, and the result of the comparison will always be false.

You could write instructions to compare two strings by comparing each character of one string to the corresponding character in the other string, such as in the following:

```
if (clubPresident[0] == clubVicePresident[0] &&
clubPresident[1] == clubVicePresident[1]) . . .
```

You also can replace this tedious method with the built-in function strcmp(). The string compare function strcmp() takes the following form:

```
strcmp(firstString, secondString);
```

If two strings are equal, then the value of the strcmp() function is 0. This might seem wrong, because you know that 0 also means false, and when two strings are equivalent, you would think the strcmp() function would have a true value. However, you should interpret the 0 as meaning “no difference” between the strings in question.

The program in Figure 5-33 illustrates how to use the strcmp() function. When firstName and secName each contain the string “Mary,” then the result of strcmp(firstName, secName) is 0, indicating no difference in the names. When you replace the contents of one string with “Danielle,” the result of strcmp(firstName, secName) is not 0, indicating a difference. Figure 5-34 shows the output for this program.

Note Depending on your compiler, you might have to add the preprocessor directive #include <string> or #include <string.h> to the program shown in Figure 5-33 in order to use the strcmp() function.

```cpp
#include <iostream>
using namespace std;
int main()
{
   char firstName[10] = { "Mary"};
   char secName[10] = { "Mary"};
   if (strcmp(firstName, secName) == 0)
      cout << "firstName" << " and " << secName <<
             " are the same" << endl;
   else
      cout << "firstName" << " and " << secName <<
             " are different" << endl;
   strcpy(firstName, "Danielle");
   if (strcmp(firstName, secName) == 0)
      cout << "firstName" << " and " << secName <<
             " are the same" << endl;
   else
      cout << "firstName" << " and " << secName <<
             " are different" << endl;
   return 0;
}
```

### Figure 5-33 Program that displays values returned by the strcmp() function
