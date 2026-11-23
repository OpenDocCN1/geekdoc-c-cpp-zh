
## SELF-TEST EXERCISES

34. Suppose ins is a file input stream that has been connected to a file with the member function open. Suppose your program has just read the last character in the file. At this point, would ins.eof() evaluate to true or false?

35. Write the definition for a void function called text_to_screen that has one formal parameter called file_stream that is of type ifstream. The precondition and postcondition for the function are as follows:

```
//Precondition: The stream file_stream has been connected
//to a file with a call to the member function open.
//Postcondition: The contents of the file connected to
//file_stream have been copied to the screen character by
//character, so that the screen output is the same as the
//contents of the text in the file.
//(This function does not close the file.)
```

## PROGRAMMING EXAMPLE

### Editing a Text File

The program discussed here is a very simple example of text editing applied to files. It might be used by a software firm to update its advertising literature. The firm has been marketing compilers for the C programming language and has recently introduced a line of C++ compilers. This program can be used to automatically generate C++ advertising material from the existing C advertising material. The program takes its input from a file that contains advertising copy that says good things about C and writes similar advertising copy about C++ in another file. The file that contains the C advertising copy is called cad.dat, and the new file that receives the C++ advertising copy is called cplus.dat. The program is shown in Display 6.8.

The program simply reads every character in the file cad.dat and copies the characters to the file cplus.dat. Every character is copied unchanged, except that when the uppercase letter 'C' is read from the input file, the program writes the string "C++" to the output file. This program assumes that whenever the letter 'C' occurs in the input file, it names the C programming language; thus, this change is exactly what is needed to produce the updated advertising copy.

Notice that the line breaks are preserved when the program reads characters from the input file and writes the characters to the output file. The new-line character '\n' is treated just like any other character. It is read from the input file with the member function get, and it is written to the output file using the insertion operator <<. We must use the member function get to read the input. If we instead use the extraction operator >> to read the input, the program would skip over all the whitespace, which means that none of the blanks and none of the new-line characters '\n' would be read from the input file, so they would not be copied to the output file.

Also notice that the member function eof is used to detect the end of the input file and end the while loop.

## Predefined Character Functions

In text processing, you often want to convert lowercase letters to uppercase or vice versa. The predefined function toupper can be used to convert a lowercase letter to an uppercase letter. For example, toupper('a') returns 'A'. If the argument to the function toupper is anything other than a lowercase letter, then toupper simply returns the argument unchanged. So toupper('A') also returns 'A'. The function tolower is similar except that it converts an uppercase letter to its lowercase version.

The functions toupper and tolower are in the library with the header file cctype, so any program that uses these functions, or any other functions in this library, must contain the following #include directive:

```
#include <cctype>
```

## DISPLAY 6.8 Editing a File of Text (part 1 of 2)

```
//Program to create a file called cplusad.dat that is identical to the file
//cad.dat, except that all occurrences of 'C' are replaced by "C++".
//Assumes that the uppercase letter 'C' does not occur in cad.dat except
//as the name of the C programming language.

#include <fstream>
#include <iostream>
#include <cstdlib>
using namespace std;

void add_plus_plus(ifstream& in_stream, ofstream& out_stream);
//Precondition: in_stream has been connected to an input file with open.
//out_stream has been connected to an output file with open.
//Postcondition: The contents of the file connected to in_stream have been
//copied into the file connected to out_stream, but with each 'C' replaced
//by "C++". (The files are not closed by this function.)
int main()
{
ifstream fin;
ofstream fout;
cout << "Begin editing files.\n";
fin.open("cad.dat");
if (fin.fail())
{
```

## DISPLAY 6.8 Editing a File of Text (part 2 of 2)

```
23      cout << "Input file opening failed.\n";
24      exit(1);
25  }
26  fout.open("cplusad.dat");
27  if (fout.fail())
28  {
29      cout << "Output file opening failed.\n";
30      exit(1);
31  }
32  add_plus_plus(fin, fout);
33  fin.close();
34  fout.close();
35  cout << "End of editing files.\n";
36  return 0;
37  }
38
39  void add_plus_plus(ifstream& in_stream, ofstream& out_stream)
40  {
41      char next;
42      in_stream.get(next);
43  while (! in_stream.eof())
44  {
45      if (next == 'C')
46          out_stream << "C++";
47      else
48          out_stream << next;
49      in_stream.get(next);
50  }
51  }
```

### cad.dat

(Not changed by program.)

C is one of the world's most modern programming languages. There is no language as versatile as C, and C is fun to use.

### cplusad.dat

(After program is run.)

C++ is one of the world's most modern programming languages. There is no language as versatile as C++, and C++ is fun to use.

### Screen Output

Begin editing files.
End of editing files.

Display 6.9 contains descriptions of some of the most commonly used functions in the library cctype.

The function isspace returns true if its argument is a whitespace character. If the argument to isspace is not a whitespace character, then isspace returns false. Thus, isspace(' ') returns true and isspace('a') returns false.

For example, the following code reads a sentence terminated by a period and echos the string with all whitespace characters replaced with the symbol '-':

```
char next;
do
{
    cin.get(next);
    if (isspace(next)) // True if the character in
        cout << '-';    // next is whitespace
    else
        cout << next;
} while (next != '.');
```

For example, if the code above is given the following input:

Ahhdo be do.

then it will produce the following output:

Ahhdo--be--do.

## PITFALL toupper and tolower Return Values

In many ways, C++ considers characters to be whole numbers, similar to the numbers of type int. Each character is assigned a number, and when the character is stored in a variable of type char, it is this number that is placed in the computer's memory. In C++ you can use a value of type char as a number—for example, by placing in a variable of type int. You can also store a number of type int in a variable of type char (provided the number is not too large). Thus, the type char can be used as the type for characters or as a type for small whole numbers.

Usually you need not be concerned with this detail and can simply think of values of type char as being characters and not worry about their use as numbers. However, when using the functions in cctype, this detail can be important. The functions toupper and tolower actually return values of type int rather than values of type char, that is, they return the number corresponding to the character we think of them as returning, rather than the character itself. Thus, the following will not output the letter 'A', but will instead output the number that is assigned to 'A':

```
cout << toupper('a');
```

| Function | Description | Example |
| :--- | :--- | :--- |
| `toupper(Char_Exp)` | Returns the uppercase version of `Char_Exp`. | `char c = toupper('a');`<br>`cout << c;`<br>**Outputs:** A |
| `tolower(Char_Exp)` | Returns the lowercase version of `Char_Exp`. | `char c = tolower('A');`<br>`cout << c;`<br>**Outputs:** a |
| `isupper(Char_Exp)` | Returns `true` provided `Char_Exp` is an uppercase letter; otherwise, returns `false`. | `if (isupper(c))`<br>` cout << c << " isuppercase.";`<br>`else`<br>` cout << c << " is not uppercase.";` |
| `islower(Char_Exp)` | Returns `true` provided `Char_Exp` is a lowercase letter; otherwise, returns `false`. | `char c = 'a';`<br>`if (islower(c))`<br>` cout << c << " is lowercase.";`<br>**Outputs:** a is lowercase. |
| `isalpha(Char_Exp)` | Returns `true` provided `Char_Exp` is a letter of the alphabet; otherwise, returns `false`. | `char c = '$';`<br>`if (isalpha(c))`<br>` cout << c << " is a letter.";`<br>`else`<br>` cout << c << " is not a letter.";`<br>**Outputs:** $ is not a letter. |
| `isdigit(Char_Exp)` | Returns `true` provided `Char_Exp` is one of the digits '0' through '9'; otherwise, returns `false`. | `if (isdigit('3'))`<br>` cout << "It's a digit.";`<br>`else`<br>` cout << "It's not a digit.";`<br>**Outputs:** It's a digit. |
| `isspace(Char_Exp)` | Returns `true` provided `Char_Exp` is a whitespace character, such as the blank or new-line symbol; otherwise, returns `false`. | `//Skips over one "word" and`<br>`//sets c equal to the first`<br>`//whitespace character after`<br>`//the "word";`<br>`do {`<br>` cin.get(c);`<br>`} while (! isspace(c));` |
