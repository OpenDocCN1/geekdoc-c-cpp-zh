C++ comments come in two forms. The first is any sequence of characters enclosed by the /* and */. The compiler ignores anything within the pair. Here’s an example:

```
string idNumber; /* Identification number of the aircraft */
```

The second, and more common, form begins with two slashes (//) and extends to the end of that line of the program:

```
string idNumber; // Identification number of the aircraft
```

The compiler ignores anything after the two slashes.

Writing fully commented programs is good programming style. A comment should appear at the beginning of a program to explain what the program does:

```
// This program computes the weight and balance of a Beechcraft
// Starship-1 airplane, given the amount of fuel, number of
// passengers, and weight of luggage in fore and aft storage.
// It assumes that there are two pilots and a standard complement
// of equipment, and that passengers weigh 170 pounds each.
```

Another good place for comments is in constant and variable declarations, where the comments explain how each identifier is used. In addition, comments should introduce each major step in a long program and should explain anything that is unusual or difficult to read (for example, a lengthy formula).

It is important to make your comments concise and to arrange them in the program so that they are easy to see and it is clear what they refer to. If comments are too long or crowd the statements in the program, they make the program more difficult to read—just the opposite of what you intended!

# QUICK CHECK

+   2.1.1 What is the name of the one function that every C++ program must have? (p. 46)
+   2.1.2 What is the purpose of a metalanguage? (p. 49)
+   2.1.3 What is a data type? (p. 52)
+   2.1.4 Use the following syntax template to decide if the string "C++ 6th edition" is a valid "Sentence." (pp. 49–50)

# Sentence

```
{
  Letter
  Digit
  Space ... } !
+
}
```

+   2.1.5 Which of the following are valid C++ identifiers? (pp. 51–52)
+   Hello Bob 6th-edition C++ maximum all_4_one
+   
+   2.1.6 The only difference between a variable declaration and a constant declaration is that the reserved word const precedes the declaration. True or false? (pp. 51–58)
+   
+   2.1.7 The reserved words listed in Appendix A cannot be used as identifiers. True or false? (p. 51)