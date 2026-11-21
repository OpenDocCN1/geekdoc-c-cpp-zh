# DISPLAY 6.9 Some Predefined Character Functions in cctype

| Function | Description | Example |
| :--- | :--- | :--- |
| `toupper(Char_Exp)` | Returns the uppercase version of `Char_Exp`. | `char c = toupper('a');
cout << c;
Outputs: A` |
| `tolower(Char_Exp)` | Returns the lowercase version of `Char_Exp`. | `char c = tolower('A');
cout << c;
Outputs: a` |
| `isupper(Char_Exp)` | Returns `true` provided `Char_Exp` is an uppercase letter; otherwise, returns `false`. | `if (isupper(c))
    cout << c << " is uppercase.";
else
    cout << c << " is not uppercase.";` |
| `islower(Char_Exp)` | Returns `true` provided `Char_Exp` is a lowercase letter; otherwise, returns `false`. | `char c = 'a';
if (islower(c))
    cout << c << " is lowercase.";
Outputs: a is lowercase.` |
| `isalpha(Char_Exp)` | Returns `true` provided `Char_Exp` is a letter of the alphabet; otherwise, returns `false`. | `char c = '5';
if (isalpha(c))
    cout << c << " is a letter.";
else
    cout << c << " is not a letter.";
Outputs: 5 is not a letter.` |
| `isdigit(Char_Exp)` | Returns `true` provided `Char_Exp` is one of the digits '0' through '9'; otherwise, returns `false`. | `if (isdigit('3'))
    cout << "It's a digit.";
else
    cout << "It's not a digit.";
Outputs: It's a digit.` |
| `isspace(Char_Exp)` | Returns `true` provided `Char_Exp` is a whitespace character, such as the blank or new-line symbol; otherwise, returns `false`. | `//Skips over one "word" and
//sets c equal to the first
//whitespace character after
//the "word":
do
{
    cin.get(c);
} while ( ! isspace(c));` |