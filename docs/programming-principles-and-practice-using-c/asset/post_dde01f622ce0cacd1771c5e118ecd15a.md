
the complexity implied by natural languages. What is written as 12.35 in English will be conventionally represented as 12,35 in most other European languages. Naturally, the C++ standard library provides facilities for dealing with that and many other natural-language-specific aspects of I/O. How do you write Chinese characters? How do you compare strings written using Malayalam characters? There are answers, but they are far beyond the scope of this book. If you need to know, look in more specialized or advanced books (such as Langer, *Standard C++ IOStreams and Locales*, and Stroustrup, *The C++ Programming Language*) and in library and system documentation. Look for *locale*; that’s the term usually applied to facilities for dealing with natural language differences.

Another source of complexity is buffering: the standard library iostreams rely on a concept called *streambuf*. For advanced work – whether for performance or functionality – with iostreams these iostreambufs are unavoidable. If you feel the need to define your own iostreams or to tune iostreams to new data sources/sinks, see Chapter 21 of *The C++ Programming Language* by Stroustrup or your system documentation.

When using C++, you may also encounter the C standard `printf()`/`scanf()` family of I/O functions. If you do, look them up in §27.6, §B.10.2, or in the excellent C textbook by Kernighan and Ritchie (*The C Programming Language*) or one of the innumerable sources on the web. Each language has its own I/O facilities; they all vary, most are quirky, but most reflect (in various odd ways) the same fundamental concepts that we have presented in Chapters 10 and 11.

The standard library I/O facilities are summarized in Appendix B. The related topic of graphical user interfaces (GUIs) is described in Chapters 12–16.

## Drill

- 1. Start a program called `Test_output.cpp`. Declare an integer `birth_year` and assign it the year you were born.
- 2. Output your `birth_year` in decimal, hexadecimal, and octal form.
- 3. Label each value with the name of the base used.
- 4. Did you line up your output in columns using the tab character? If not, do it.
- 5. Now output your age.
- 6. Was there a problem? What happened? Fix your output to decimal.
- 7. Go back to 2 and cause your output to show the base for each output.
- 8. Try reading as octal, hexadecimal, etc.:
  `cin >> a >> oct >> b >> hex >> c >> d;`
  `cout << a << '\t' << b << '\t' << c << '\t' << d << '\n';`
  Run this code with the input

  1234 1234 1234 1234

  Explain the results.

- 9. Write some code to print the number 1234567.89 three times, first using **general**, then **fixed**, then **scientific** forms. Which output form presents the user with the most accurate representation? Explain why.

- 10. Make a simple table including last name, first name, telephone number, and email address for yourself and at least five of your friends. Experiment with different field widths until you are satisfied that the table is well presented.

## Review

- 1. Why is I/O tricky for a programmer?
- 2. What does the notation `<< hex do`?
- 3. What are hexadecimal numbers used for in computer science? Why?
- 4. Name some of the options you may want to implement for formatting integer output.
- 5. What is a manipulator?
- 6. What is the prefix for decimal? For octal? For hexadecimal?
- 7. What is the default output format for floating-point values?
- 8. What is a field?
- 9. Explain what `setprecision()` and `setw()` do.
- 10. What is the purpose of file open modes?
- 11. Which of the following manipulators does not “stick”: hex, scientific, setprecision, showbase, setw?
- 12. What is the difference between character I/O and binary I/O?
- 13. Give an example of when it would probably be beneficial to use a binary file instead of a text file.
- 14. Give two examples where a stringstream can be useful.
- 15. What is a file position?
- 16. What happens if you position a file position beyond the end of file?
- 17. When would you prefer line-oriented input to type-specific input?
- 18. What does `isalnum(c)` do?

## Terms

| binary | hexadecimal | octal |
| :--- | :--- | :--- |
| character classification | irregularity | output formatting |
| decimal | line-oriented input | regularity |
| file positioning | manipulator | scientific |
| fixed | nonstandard separator | setprecision |
| general | noshowbase | showbase |

## Exercises

- 1. Write a program that reads a text file and converts its input to all lower case, producing a new file.

- 2. Write a program that removes all vowels from a file ("disemvowels"). For example, Once upon a time! becomes nc pn tm!. Surprisingly often, the result is still readable; try it on your friends.

- 3. Write a program called multi-input.cpp that prompts the user to enter several integers in any combination of octal, decimal, or hexadecimal, using the 0 and 0x base suffixes; interprets the numbers correctly; and converts them to decimal form. Then your program should output the values in properly spaced columns like this:

| 0x43 | hexadecimal | converts to | 67 | decimal |
| 0123 | octal | converts to | 83 | decimal |
| 65 | decimal | converts to | 65 | decimal |

- 4. Write a program that reads strings and for each string outputs the character classification of each character, as defined by the character classification functions presented in §11.6. Note that a character can have several classifications (e.g., x is both a letter and an alphanumeric).

- 5. Write a program that replaces punctuation with whitespace. For example, "– don’t use the as-if rule." becomes " don’t use the as if rule ".

- 6. Modify the program from the previous exercise so that it replaces “don’t” with do not, can’t with cannot, etc.; leaves hyphens within words intact (so that we get “ do not use the as-if rule ”); and converts all characters to lower case.

- 7. Use the program from the previous exercise to make a dictionary (as an alternative to the approach in §11.7). Run the result on a multi-page text file, look at the result, and see if you can improve the program to make a better dictionary.

- 8. Split the binary I/O program from §11.3.2 into two: one program that converts an arbitrary text file into binary and one program that reads binary and converts it to text. Test these programs by comparing a text file with what you get by converting it to binary and back.

- 9. Write a function vector<string> split(const string& s) that returns a vector of whitespace-separated substrings from the argument s.

- 10. Write a function vector<string> split(const string& s, const string& w) that returns a vector of whitespace-separated substrings from the argument s, where whitespace is defined as “ordinary whitespace” plus the characters in w.

- 11. Reverse the order of characters in a text file. For example, asdfghjkl becomes lkjhgfdsa. Hint: “file open modes.”

- 12. Reverse the order of words (defined as whitespace-separated strings) in a file. For example, **Norwegian Blue parrot** becomes **parrot Blue Norwegian**. You are allowed to assume that all the strings from the file will fit into memory at once.

- 13. Write a program that reads a text file and writes out how many characters of each character classification (§11.6) are in the file.

- 14. Write a program that reads a file of whitespace-separated numbers and outputs a file of numbers using scientific format and precision 8 in four fields of 20 characters per line.

- 15. Write a program to read a file of whitespace-separated numbers and output them in order (lowest value first), one value per line. Write a value only once, and if it occurs more than once write the count of its occurrences on its line. For example, "7 5 5 7 3 11 7 5" should give

```
3
5   3
7   3
11   1
```

## Postscript

Input and output are messy because our human tastes and conventions have not followed simple-to-state rules and straightforward mathematical laws. As programmers, we are rarely in a position to dictate that our users depart from their preferences, and when we are, we should typically be less arrogant than to think that we can provide a simple alternative to conventions built up over time. Consequently, we must expect, accept, and adapt to a certain messiness of input and output while still trying to keep our programs as simple as possible – but no simpler.
