The second example, however, will cause the program to terminate abnormally, so you at least know that something is wrong;

```
string str("Mary");
cout << str.at(6) << endl;
```

But be warned that some systems give very poor error messages when str.at(i) has an illegal index .

You can change a single character in the string by assigning a char value to the indexed variable, such as str[i]. This may also be done with the member function at. For example, to change the third character in the string object str to 'X', you can use either of the following code fragments:

```
str.at(2) = 'X';
```

or

```
str[2] = 'X';
```

As in an ordinary array of characters, character positions for objects of type string are indexed starting with 0, so the third character in a string is in index position 2.

Display 8.7 gives a partial list of the member functions of the class string. In many ways, objects of the class string are better behaved than the C strings we introduced in Section 8.1. In particular, the == operator on objects of the string class returns a result that corresponds to our intuitive notion of strings being equal—namely, it returns true if the two strings contain the same characters in the same order, and returns false otherwise. Similarly, the comparison operators <, >, <=, >= compare string objects using lexicographic ordering. (Lexicographic ordering is alphabetical ordering using the order of symbols given in the ASCII character set in Appendix 3. If the strings consist of all letters and are both either all uppercase or all lowercase letters, then for this case lexicographic ordering is the same as everyday alphabetical ordering.)

# DISPLAY 8.7 Member Functions of the Standard Class string (part 1 of 2)

| Example | Remarks |
|---|---|
| **Constructors** | |
| `string str;` | Default constructor creates empty string str. |
| `string str("sample");` | Creates a string object with data "sample". |
| `string str (a_string);` | Creates a string object str that is a copy of a_string; a_string is an object of the class string. |