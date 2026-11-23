
cout << symbol;
} while (symbol != '\n');
cout << "That's all for this demonstration.";

This loop will read any line of input and echo it exactly, including blanks. The following is a sample dialogue produced by this code:

```
Enter a line of input and I will echo it:
Do Be Do 1 2 34
Do Be Do 1 2 34
That's all for this demonstration.
```

Notice that the new-line character '\n' is both read and output. Since '\n' is output, the string that begins with the word "That's" is on a new line.

## The Member Function get

Every input stream has a member function named get that can be used to read one character of input. Unlike the extraction operator >>, get reads the next input character, no matter what that character is. In particular, get reads a blank or the new-line character '\n' if either of these is the next input character. The function get takes one argument, which should be a variable of type char. When get is called, the next input character is read and the argument variable (called Char_Variable below) has its value set equal to this input character.

### SYNTAX

```
Input_Stream.get(Char_Variable);
```

### EXAMPLE

```
char next_symbol;
cin.get(next_symbol);
```

If you wish to use get to read from a file, you use an input-file stream in place of the stream cin. For example, if in_stream is an input stream for a file, then the following reads one character from the input file and places the character in the char variable next_symbol:

```
in_stream.get(next_symbol);
```

Before you can use get with an input-file stream such as in_stream, your program must first connect the stream to the input file with a call to open.

## '\n' and "\n"

'\n' and "\n" sometimes seem like the same thing. In a cout statement, they produce the same effect, but they cannot be used interchangeably in all situations. '\n' is a value of type char and can be stored in a variable of type char. On the other hand, "\n" is a string that happens to be made up of exactly one character. Thus, "\n" is not of type char and cannot be stored in a variable of type char.

The member function put is analogous to the member function get except that it is used for output rather than input. put allows your program to output one character. The member function put takes one argument, which should be an expression of type char, such as a constant or a variable of type char. The value of the argument is output to the stream when the function is called. For example, the following outputs the letter 'a' to the screen:

```
cout.put('a');
```

The function cout.put does not allow you to do anything you could not do by using the methods we discussed previously, but we include it for completeness.

If your program uses cin.get or cout.put, then just as with other uses of cin and cout, your program should include the following directive:

```
#include <iostream>
```

Similarly, if your program uses get for an input-file stream or put for an output-file stream, then just as with any other file I/O, your program should contain the following directive:

```
#include <fstream>
```

## The Member Function put

Every output stream has a member function named put, which takes one argument which should be an expression of type char. When the member function put is called, the value of its argument (called Char_Expression below) is output to the output stream.

### SYNTAX

```
Output_Stream.put(Char_Expression);
```

### EXAMPLES

```
cout.put(next_symbol);
cout.put('a');
```

If you wish to use put to output to a file, you use an output-file stream in place of the stream cout. For example, if out_stream is an output stream for a file, then the following will output the character 'Z' to the file connected to out_stream:

```
out_stream.put('Z');
```

Before you can use put with an output-file stream, such as out_stream, your program must first connect the stream to the output file with a call to the member function open.

When using either of these include directives, your program must also include the following:

```
using namespace std;
```

## The putback Member Function (Optional)

Sometimes your program needs to know the next character in the input stream. However, after reading the next character, it might turn out that you do not want to process that character and so you would like to simply put it back in the input stream. For example, if you want your program to read up to but not including the first blank it encounters in an input stream, then your program must read that first blank in order to know when to stop reading—but then that blank is no longer in the stream. Some other part of your program might need to read and process this blank. There are a number of ways to deal with this sort of situation, but the easiest is to use the member function putback. The function putback is a member of every input stream. It takes one argument of type char and it places the value of that argument back in the input stream. The argument can be any expression that evaluates to a value of type char.

For example, the following code will read characters from the file connected to the input stream fin and write them to the file connected to the output stream fout. The code reads characters up to, but not including, the first blank it encounters.

```
fin.get(next);
while (next != ' ')
{
    fout.put(next);
    fin.get(next);
}
fin.putback(next);
```

Notice that after this code is executed, the blank that was read is still in the input stream fin, because the code puts it back after reading it.

Notice that putback places a character in an input stream, while put places a character in an output stream. The character that is put back into the input stream with the member function putback need not be the last character read; it can be any character you wish. If you put back a character other than the last character read, the text in the input file will not be changed by putback, although your program will behave as if the text in the input file had been changed.

## PROGRAMMING EXAMPLE Checking Input

If a user enters incorrect input, the entire run of the program can become worthless. To ensure that your program is not hampered by incorrect input, you should use input functions that allow the user to reenter input until the input is correct. The function get_int in Display 6.7 asks the user whether the input is correct and asks for a new value if the user says the input is incorrect. The program in Display 6.7 is just a driver program to test the function get_int, but the function, or one very similar to it, can be used in just about any kind of program that takes its input from the keyboard.

Notice the call to the function new_line(). The function new_line reads all the characters on the remainder of the current line but does nothing with them. This amounts to discarding the remainder of the line. Thus, if the user types in No, then the program reads the first letter, which is N, and then calls the function new_line, which discards the rest of the input line. This means that if the user types 75 on the next input line, as shown in the sample dialogue, the program will read the number 75 and will not attempt to read the letter o in the word No. If the program did not include a call to the function new_line, then the next item read would be the o in the line containing No instead of the number 75 on the following line.

## DISPLAY 6.7 Checking Input (part 1 of 2)

```
1 //Program to demonstrate the functions new_line and get_int.
2 #include <iostream>
3 using namespace std;
4
5 void new_line( );
6 //Discards all the input remaining on the current input line.
7 //Also discards the '\n' at the end of the line.
8 //(This version works only for input from the keyboard.
9
10 void get_int(int& number);
11 //Postcondition: The variable number has been
```

## DISPLAY 6.7 Checking Input (part 2 of 2)

```
//given a value that the user approves of.

int main( )
{
   int n;

   get_int(n);
   cout << "Final value read in = " << n << endl
        << "End of demonstration.\n";
   return 0;
}

//Uses iostream:
void new_line( )
{
   char symbol;
   do
      cin.get(symbol);
   while (symbol != '\n');
}

//Uses iostream:
void get_int(int& number)
{
   char ans;
   do
   {
      cout << "Enter input number: ";
      cin >> number;
      cout << "You entered " << number
           << ". Is that correct? (yes/no): ";
      cin >> ans;
      new_line( );
   } while ((ans != 'Y') && (ans != 'y'));
}
```

## Sample Dialogue

Enter input number: 57
You entered 57. Is that correct? (yes/no): No
Enter input number: 75
You entered 75. Is that correct? (yes/no): yes
Final value read in = 75
End of demonstration.
