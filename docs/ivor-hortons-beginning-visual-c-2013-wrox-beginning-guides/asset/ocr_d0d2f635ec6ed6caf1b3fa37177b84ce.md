You can see that the relationship between the nested ifs and the output statement is much easier to follow because of the indentation applied to each.

A typical output from this example is:

```
Enter a letter: T
You entered a capital letter.
```

You could easily arrange to change uppercase to lowercase by adding just one extra statement to the if, checking for uppercase:

```
if(letter >= 'A')         // Test for 'A' or larger
    if(letter <= 'Z')     // Test for 'Z' or smaller
    {
        cout << endl
            << "You entered a capital letter."
            << endl;
        letter += 'a' - 'A'; // Convert to lowercase
    }
return 0;
}
```

The statement for converting from uppercase to lowercase increments the letter variable by the value 'a' - 'A'. It works because the ASCII codes for 'a' to 'z' and 'A' to 'Z' are two groups of consecutive numerical codes, decimal 65 to 90 and 97 to 122, respectively, so the expression 'a' - 'A' represents the value to be added to an uppercase letter to get the equivalent lowercase letter and corresponds to 97-65, which is 32. Thus, if you add 32 to the code value for 'K', which is 75, you get 107, which is the code value for 'k'.

You could equally use the equivalent ASCII values for the letters here, but by using the letters you've ensured that this code would work on computers where the characters were not ASCII, as long as both the upper- and lowercase sets are represented by a contiguous sequence of numeric values.

There is a standard library function to convert letters to uppercase, so you don't normally need to program this yourself. It has the name toupper() and appears in the ctype standard header file. You will see more about standard library facilities when you get to look at how functions are written.

# The Extended if Statement

The if statement that you have been using so far executes a statement if the condition specified returns true. Program execution then continues with the next statement in sequence. You also have a version of the if that allows one statement to be executed if the condition returns true, and a different statement to be executed if the condition returns false. Execution then continues with the next statement in sequence. As you saw in Chapter 2, a block of statements can always replace a single statement, so this also applies to these ifs.