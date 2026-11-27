copy its contents to the screen by reading the file one character at a time:

```
char ch;
infile = fopen(filename, "r");
while (!feof(infile)) {
    ch = fgetc(infile);
    putchar(ch);
}
```

# The peek Member Function

The peek member function is similar to get, but there is an important difference. When the get member function reads a character from the character available from the input stream and simultaneously removes that character from the stream. The peek member function makes a copy of the next character available but leaves the character itself in the input stream. In other words, peek() is like getc() but peek() just "looks" at the next character without actually reading it. To see the difference, suppose a newly opened sequence of statements reading "ab". Then the

```
char ch = infile.get(); // Read a character
cout << ch; // Output the character
ch = infile.peek(); // Look at the next character
cout << ch; // Output the character
```

will print the two characters "ab" on the screen. However, the statements

```
char ch = infile.peek(); // Return the next character
cout << ch; // Output the character
ch = infile.get(); // Output the character
cout << ch; // Output the character
```

will print the two characters "aa" on the screen.

The peek function is useful when you need to know what kind of data you are about to read before you actually read it, so you can decide how to proceed. For example, suppose you are writing a numeric operator >>, but if the data is a non-numeric sequence of characters, then it should be read with get or getline. The