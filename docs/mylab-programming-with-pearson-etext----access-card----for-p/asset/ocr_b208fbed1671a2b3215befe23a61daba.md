28. This code contains an infinite loop and will continue as long as the user continues to give it input. The Boolean expression (next != '\n') is always true because next is filled via the statement cin >> next;

and this statement always skips the new-line character '\n' (as well as any blanks). The code will run and if the user gives no additional input, the dialogue will be as follows:

![](bbox=[0.28, 0.25, 0.62, 0.3])

Notice that the code in Self-Test Exercise 27 used cin.get(), so it reads every character, whether the character is a blank or not, and then it outputs every other character. So the code in Self-Test Exercise 27 outputs every other character even if the character is a blank. On the other hand, the code in this Self-Test Exercise uses cin and >>, so it skips over all blanks and considers only nonblank characters (which in this case are the digits '0' through '9'). Thus, this code outputs every other nonblank character. The two '1' characters in the output are the first character in the input 10 and the first character in the input 11.

```
29. void copy_char(istream& source_file)
{
    char next;
    source_file.get(next);
    cout << next;
}
```

```
30. void copy_line(istream& source_file)
{
    char next;
    do
    {
        source_file.get(next);
        cout << next;
    } while (next != '\n');
}
```

```
31. void send_line(ostream& target_stream)
{
    char next;
    do
    {
        cin.get(next);
        target_stream << next;
    } while (next != '\n');
}
```