
Notice the Boolean expression that ends the `do-while` loop in the function `get_int`. If the input is not correct, the user is supposed to type No (or some variant such as `no`), which will cause one more iteration of the loop. However, rather than checking to see if the user types a word that starts with 'N', the `do-while` loop checks to see if the first letter of the user's response is not equal to 'Y' (and not equal to the lowercase version of 'Y'). As long as the user makes no mistakes and responds with some form of Yes or No, but never with anything else, then checking for No or checking for not being Yes are the same thing. However, since the user might respond in some other way, checking for not being Yes is safer. To see why this is safer, suppose the user makes a mistake in entering the input number. The computer echoes the number and asks if it is correct. The user should type in No, but suppose the user makes a mistake and types in Bo, which is not unlikely since 'B' is right next to 'N' on the keyboard. Since 'B' is not equal to 'Y', the body of the `do-while` loop will be executed, and the user will be given a chance to reenter the input. But, what happens if the correct response is Yes and the user mistakenly enters something that begins with a letter other than 'Y' or 'y'? In that case, the loop should not iterate, but it does iterate one extra time. This is a mistake, but not nearly as bad a mistake as the one discussed in the last paragraph. It means the user must type in the input number one extra time, but it does not waste the entire run of the program. When checking input, it is better to risk an extra loop iteration than to risk proceeding with incorrect input.

> When in doubt, enter the input again

## PITFALL Unexpected '\n' in Input

When using the member function `get`, you must account for every character of input, even the characters you do not think of as being symbols, such as blanks and the new-line character '\n'. A common problem when using get is forgetting to dispose of the '\n' that ends every input line. If there is a new-line character in the input stream that is not read (and usually discarded), then when your program next expects to read a 'real' symbol using the member function get, it will instead read the character '\n'. To clear the input stream of any leftover '\n' characters, you can use the function `new_line`, which we defined in Display 6.7. Let's look at a concrete example. It is legal to mix the different forms of cin. For example, the following is legal:

```
cout << "Enter a number:\n";
int number;
cin >> number;
cout << "Now enter a letter:\n";
char symbol;
cin.get(symbol);
```

However, this mixing can produce problems, as illustrated by the following dialogue:

![](img/c90b04008604404dac5baf37159858ca_377_0.png)

With this dialogue, the value of number will be 21, as you expect. However, if you expect the value of the variable symbol to be 'A', you will be disappointed. The value given to symbol is '\n'. After reading the number 21, the next character in the input stream is the new-line character, '\n', and so that is read next. Remember, get does not skip over line breaks and spaces. (In fact, depending on what is in the rest of the program, you may not even get a chance to type in the A. Once the variable symbol is filled with the character '\n', the program proceeds to whatever statement is next in the program. If the next statement sends output to the screen, the screen will be filled with output before you get a chance to type in the A.)

Either of the following rewritings of the previous code will cause the previous dialogue to fill the variable number with 21 and fill the variable symbol with 'A':

```
cout << "Enter a number:\n";
int number;
cin >> number;
cout << "Now enter a letter:\n";
char symbol;
cin >> symbol;
```

Alternatively, you can use the function new_line, defined in Display 6.7, as follows:

```
cout << "Enter a number:\n";
int number;
cin >> number;
new_line();
cout << "Now enter a letter:\n";
char symbol;
cin.get(symbol);
```

As this second rewrite indicates, you can mix the two forms of cin and have your program work correctly, but it does require some extra care.

![](img/c90b04008604404dac5baf37159858ca_377_1.png)

Similarly, if you want to define a function that takes an output stream as an argument and you want that argument to be cout in some cases and an output file stream in other cases, then use a formal parameter of type ostream. However, an output-file stream, even if used as an argument of type ostream, must still be declared to be of type ofstream. You cannot open or close a stream parameter of type istream or ostream. Open these objects before passing them to your function and close them after the call.

## PROGRAMMING EXAMPLE Another new_line Function

As another example of how you can make a stream function more versatile, consider the function new_line in Display 6.7. That function works only for input from the keyboard, which is input from the predefined stream cin. The function new_line in Display 6.7 has no arguments. Below we have rewritten the function new_line so that it has a formal parameter of type istream for the input stream:

```
//Uses iostream:
void new_line(istream& in_stream)
{
    char symbol;
    do
        in_stream.get(symbol);
    } while (symbol != '\n');
}
```

Now, suppose your program contains this new version of the function new_line. If your program is taking input from an input stream called fin (which is connected to an input file), the following will discard all the input left on the line currently being read from the input file:

```
new_line(fin);
```

On the other hand, if your program is also reading some input from the keyboard, the following will discard the remainder of the input line that was typed in at the keyboard:

```
new_line(cin);
```

If your program has only the rewritten version of new_line above, which takes a stream argument such as fin or cin, you must always give the stream name, even if the stream name is cin. But thanks to overloading, you can have both versions of the function new_line in the same program: the version with

### Using both versions of new_line

no arguments that is given in Display 6.7 and the version with one argument of type istream that we just defined. In a program with both definitions of new_line, the following two calls are equivalent:

```
new_line(cin);
```

and

```
new_line();
```

You do not really need two versions of the function new_line. The version with one argument of type istream can serve all your needs. However, many programmers find it convenient to have a version with no arguments for keyboard input, since keyboard input is used so frequently.

## Default Arguments for Functions (Optional)

An alternative to having two versions of the new_line function is to use default arguments. In the following code, we have rewritten the new_line function a third time:

```
//Uses iostream:
void new_line(istream& in_stream = cin)
{
   char symbol;
   do
      in_stream.get(symbol);
   } while (symbol != '\n');
}
```

If we call this function as

```
new_line();
```

the formal parameter takes the default argument cin. If we call this as

```
new_line(fin);
```

the formal parameter takes the argument provided in the call to fin. This facility is available to us with any argument type and any number of arguments.

If some parameters are provided default arguments and some are not, the formal parameters with default arguments must all be together at the end of the argument list. If you provide several defaults and several nondefault arguments, the call may provide either as few arguments as there are nondefault arguments or more arguments, up to the number of parameters. The arguments will be applied to the parameters without default arguments in order, and then will be applied to the parameters with default arguments up to the number of parameters.
