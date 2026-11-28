# Program 12-13 (continued)

```
int main()
{
    // Define array to hold the string
    const int S_LENGTH = 51;
    char userString[S_LENGTH];

    char letter; // User input

    // Read the string and the letter to count
    cout << "Enter a string (up to "
         << S_LENGTH - 1 << " characters): ";
    cin.getline(userString, S_LENGTH);
    cout << "Enter a character and I will tell you how many\n";
    cout << "times it appears in the string: ";
    cin >> letter;

    // Output the results of the letter count
    cout << letter << " appears ";
    cout << countChars(userString, letter) << " times.\n";
    return 0;
}
//******************************************************************
// Definition of countChars. The parameter strPtr is *
// a pointer that points to a string. The parameter *
// ch is a character that the function searches for *
// in the string. The function returns the number of *
// times the character appears in the string. *
//******************************************************************
int countChars(const char *strPtr, char ch)
{
    int count = 0;
    while (*strPtr != '\0')
    {
        if (*strPtr == ch)
            count++;
        strPtr++;
    }
    return count;
}
```

**Program Output with Example Input Shown in Bold**
Enter a string (up to 50 characters): **Starting Out With C++**[Enter]
Enter a character and I will tell you how many
times it appears in the string: **t**[Enter]
t appears 4 times.

In the function countChars, strPtr points to the C-string that is to be searched and ch contains the character to look for. The while loop repeats as long as the character strPtr points to is not the null terminator:
`while (*strPtr != '\0')`