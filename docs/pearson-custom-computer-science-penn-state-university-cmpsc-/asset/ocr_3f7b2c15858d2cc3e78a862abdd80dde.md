```
void nameSlice(char []); // Function prototype

int main()
{
    const int SIZE = 41; // Array size
    char name[SIZE]; // To hold the user's name

    cout << "Enter your first and last names, separated ";
    cout << " by a space\n";
    cin.getline(name, SIZE);
    nameSlice(name);
    cout << "Your first name is: " << name << endl;

    return 0;
}
```

```
//************************************************************
// Definition of function nameSlice. This function accepts a *
// character array as its argument. It scans the array looking *
// for a space. When it finds one, it replaces it with a null *
// terminator. *
//************************************************************
```

```
void nameSlice(char userName[])
{
    int count = 0; // Loop counter

    // Locate the first space, or the null terminator if there
    // are no spaces.
    while (userName[count] != ' ' && userName[count] != '\0')
    count++;

    // If a space was found, replace it with a null terminator.
    if (userName[count] == ' ')
    userName[count] = '\0';
}
```

# Program Output with Example Input Shown in Bold

Enter your first and last names, separated by a space:
Jimmy Jones [Enter]
Your first name is: Jimmy

The following loop in lines 35 and 36 starts at the first character in the array and scans the string searching for either a space or a null terminator:

while (userName[count] != ' ' && userName[count] != '\0')
    count++;

If the character in userName[count] isn't a space or the null terminator, count is incremented, and the next character is examined. With the example input "Jimmy Jones," the loop finds the space separating "Jimmy" and "Jones" at userName[5]. When the loop stops, count is set to 5. This is illustrated in Figure 3.