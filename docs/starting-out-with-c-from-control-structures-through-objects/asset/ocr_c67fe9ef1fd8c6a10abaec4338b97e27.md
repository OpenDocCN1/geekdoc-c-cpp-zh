# Reading a Line of Input into a string Object

If you want to read a line of input (with spaces) into a string object, use the getline() function. Here is an example:

```
string name;
cout << "What is your name? ";
getline(cin, name);
```

The getline() function's first argument is the name of a stream object you wish to read the input from. The function call above passes the cin object to getline(), so the function reads a line of input from the keyboard. The second argument is the name of a string object. This is where getline() stores the input that it reads.

# Comparing and Sorting string Objects

There is no need to use a function such as strcmp to compare string objects. You may use the <, >, >=, <=, ==, and != relational operators. For example, assume the following definitions exist in a program:

```
string set1 = "ABC";
string set2 = "XYZ";
```

The object set1 is considered less than the object set2 because the characters “ABC” alphabetically precede the characters “XYZ.” So, the following if statement will cause the message “set1 is less than set2” to be displayed on the screen.

```
if (set1 < set2)
   cout << "set1 is less than set2.\n";
```

Relational operators perform comparisons on string objects in a fashion similar to the way the strcmp function compares C-strings. One by one, each character in the first operand is compared with the character in the corresponding position in the second operand. If all the characters in both strings match, the two strings are equal. Other relationships can be determined if two characters in corresponding positions do not match. The first operand is less than the second operand if the mismatched character in the first operand is less than its counterpart in the second operand. Likewise, the first operand is greater than the second operand if the mismatched character in the first operand is greater than its counterpart in the second operand.

For example, assume a program has the following definitions:

```
string name1 = "Mary";
string name2 = "Mark";
```

The value in name1, “Mary,” is greater than the value in name2, “Mark.” This is because the “y” in “Mary” has a greater ASCII value than the “k” in “Mark.”

string objects can also be compared to C-strings with relational operators. Assuming str is a string object, all of the following are valid relational expressions:

```
str > "Joseph"
"Kimberly" < str
str == "William"
```