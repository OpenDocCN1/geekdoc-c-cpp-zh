
different—the higher the floor, the higher the rent (the view is better), and the rent is higher for apartments with more bedrooms. Table 5-2 shows the rental amounts.

| Floor | Zero Bedrooms | One Bedroom | Two Bedrooms |
|---|---|---|---|
| 0 | 400 | 450 | 510 |
| 1 | 500 | 560 | 630 |
| 2 | 625 | 676 | 740 |
| 3 | 1000 | 1250 | 1600 |

Table 5-2 Rents charged (in dollars)

To determine a tenant's rent, you need to know two pieces of information: the floor on which the tenant rents an apartment and the number of bedrooms in the apartment. Within a C++ program, you can declare an array of rents using the following code:

```
int rents[4][3] = { { 400, 450, 510 },
{ 500, 560, 630 },
{ 625, 676, 740 },
{ 1000, 1250, 1600 } };
```

Assuming you declare two integers to hold the floor number and bedroom count as:

```
int floor, bedrooms;
```

Then any tenant's rent can be referred to as rents[floor][bedrooms].

Figure 5-26 shows a program that contains a two-dimensional array that holds rent values. The user is prompted for a value for each of the subscripts, floor and bedrooms, and the appropriate rent is displayed. Figure 5-27 shows a typical execution.

```
#include <iostream>
using namespace std;
int main()
{
int rents[4][3] = { { 400, 450, 510 },
{ 500, 560, 630 },
{ 625, 676, 740 },
{ 1000, 1250, 1600 } };
int floor, bedrooms;
cout << "What floor do you want? ";
cin >> floor;
cout << "How many bedrooms do you want? ";
cin >> bedrooms;
cout << "The rent is $" << rents[floor][bedrooms] << endl;
return 0;
}
```

Figure 5-26 A program that displays a rent based on floor and number of bedrooms

![](img/931ae0131a3043a96531f0f62c6ccd8c_211_0.png)

Figure 5-27 Typical execution of program in Figure 5-26

In the program in Figure 5-26, nothing prevents the user from entering out-of-bounds values for floor and bedrooms. For example, if the user requests an apartment on floor 0 with four bedrooms, or floor 10 with five bedrooms, invalid rent values will be displayed. A superior program might either display an error message or force the user’s values to be in a range before accessing the array.

> You can often use the complexities of using two-dimensional arrays to your advantage. For example, you can use a two-dimensional array as a structure (or class, as you learn in the next chapter), and using a single-dimensional array.

C++ supports arrays of three, four, or more dimensions. Generally, any array with more than one dimension is a multidimensional array. There is no limit to the number of dimensions a C++ array can have, but in Visual Studio, the size of the array cannot exceed 2,147,483,647 bytes. For practical purposes, it is difficult to work with an array that has more than three or four dimensions.

## TWO TRUTHS AND A LIE: USING TWO-DIMENSIONAL ARRAYS

- 1. The following array declaration contains five rows and four columns: `int idNumbers[5][4];`
- 2. After the following array declaration, the value of `money[3][6]` is 0: `double money[4][7] = {{9.99, 12.43}};`
- 3. After the following declaration, the value of `initial[2][0]` is 'C': `char initial[4][2] = {{'A', 'B'}, {'C', 'D'}, {'E', 'F'}, {'G', 'H'}};`
- The false statement is #3. The value of initial[2][0] is in the third row and first column. The assigned value there is 'E'.

## USING CHARACTER ARRAY STRINGS

In C++ a character variable can hold a single character value, such as 'A' or '9'. Single character values are always expressed within single quotation marks. In C++, if you want to express multiple character values as a constant, such as a first name or a book title, you use double quotation marks. A C++ value expressed within double quotation marks is commonly called a string, or a literal string.

> You can type two characters within single quotation marks, but only when they represent a single character. For example, '\n' represents the newline character. (Remember, the newline character contains the code that moves subsequent output to the next line.) You actually type a backslash and an n within the single quotation marks, but you can do so only because the combination represents one character stored in computer memory.

You already have used literal strings with cout statements, as in cout << "Hello". Just as a value such as 14 is a numeric constant, a value such as "Hello" is referred to as a string constant. When you want to store a value such as 14 in a variable, you declare a numeric variable by giving it a type and a name. When you want to store a value such as "Hello", you must create a string variable in one of two ways:

- You can create a string as an array of characters.
- You can create a string using the string class defined in the C++ standard library.

## STRINGS CREATED AS ARRAYS OF CHARACTERS

In C++ an array of characters and a string can be declared in the same way. You might create an array of characters if you need to store six one-letter department codes, or five one-letter grades that can be assigned on a test. These examples are called character arrays. When you want to store related characters that are used together, such as someone's name, then the characters constitute a string. You also can store the individual characters of a string in an array. However, C++ programmers do not refer to an array of characters as a string unless the last usable character in the string is the null character. The null character is represented by the combination '\0' (backslash and zero), or by using the constant NULL that is available if you use the statement #include<iostream> at the top of any file you compile.

> The constant NULL is defined in several other files in addition to iostream. However, if you are including iostream because you want to use cin and cout, then you automatically have access to the NULL constant.

If you want to declare a string named firstName and initialize it to "Mary", each of the following statements provides the same result.

```
char firstName[5] = "Mary";
char firstName[5] = {'M','a','r','y'};
char firstName[5] = "Mary";
char firstName[5] = {'M','a','r','y'};
char firstName[5] = {'M', 'a', 'r', 'y', '\0'};
```

Each statement reserves five character positions, and stores an 'M' at firstName[0], an 'a' at firstName[1], an 'r' at firstName[2], a 'y' at firstName[3], and a '\0' at firstName[4]. (When you store a string, the curly braces are optional, but when you store individual characters, you must include them.)

Assuming the compiler assigns the firstName array to memory address 2000, and assuming that character variables occupy one byte of storage in your computer system, Figure 5-28 shows how firstName looks in memory.

| 2000 | 2001 | 2002 | 2003 | 2004 |
|---|---|---|---|---|
| 'M' | 'a' | 'r' | 'y' | '\0' |
| firstName[0] | firstName[1] | firstName[2] | firstName[3] | firstName[4] |

Figure 5-28 How firstName appears in computer memory

When you use cout to display a string, as in the statement cout << firstName, cout begins to display characters at the memory address firstName, and continues to display characters until it encounters a NULL. Whether you write cout << firstName; (output starting at firstName) or cout << &firstName[0]; (output starting at the address of the first character of firstName), the output is the same. Output for each statement starts at the beginning address of the array named firstName, and prints characters until the NULL is encountered. If you destroy the NULL at the end of firstName, perhaps by making a statement such as firstName[4] = 'X', then the results of cout << firstName; are unpredictable. The next NULL might be stored at the next byte of memory, or it might be hundreds or thousands of bytes away. C++ prints every character, starting at the beginning address, until it encounters the NULL.

> If you create a firstName string and initialize it to "Mary", and then use the C++ statement cout << firstName[0];, the output is only the character 'M'. Without using the address operator, each element in the character array is just a character.

> If you create a firstName string and initialize it to "Mary", and then use the C++ statement cout << firstName[1];, the output is 'a'. Output begins at the address of firstName[1] (the 'a'), and continues until the NULL (the next character after the 'y').

You can easily provide more space than the characters in a string require. For example, you might declare a string to be 15 characters so it can store longer and shorter names at different times. The statement char firstName[15] = {"Mary"}; assigns 'M' to firstName[0], 'a' to firstName[1], and so on, just as in the string declared with five characters. The last character assigned is the NULL character, which is assigned to firstName[4]. The difference is that with this string, positions 5 through 14 are unused. The statement cout << firstName; still displays the first four letters of "Mary" and stops at the NULL.

## SPECIAL STRING-HANDLING PROBLEMS WHEN USING CHARACTER ARRAYS

When strings are declared as character arrays, using them presents some special handling problems. These problems occur when you:

- try to input a string value that includes whitespace
- try to assign one string to another using the assignment operator
- try to compare strings using the comparison operator
- exceed the bounds of an array

## PITFALL: TRYING TO INPUT A STRING VALUE INCLUDING WHITESPACE

When you use the cin statement with a string, cin stops adding characters to the string when it encounters whitespace. Often, this means that cin stops when the user presses the Enter key, but cin also stops when the user presses the spacebar or the Tab key. Consider the
