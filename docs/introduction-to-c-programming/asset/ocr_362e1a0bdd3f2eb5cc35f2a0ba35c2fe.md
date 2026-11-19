Both of these library functions are defined in the cctype library, so you should include the appropriate #include statement at the beginning of the program:

```
#include <cctype>
```

compiEx3.cpp

```
// Compound if Example 3
#include <iostream>
#include <cctype>
int main() {
  char letter;
  cout << "Compound if Example 3" << endl << endl;
  cout << "Enter a letter: ";
  cin >> letter;
  if (isalpha(letter)) {
    letter = toupper(letter);
    if (letter == 'A' || letter == 'E' || letter == 'I' ||
        letter == 'O' || letter == 'U')
      cout << "The letter is a vowel." << endl;
    else
      cout << "The letter is a consonant." << endl;
  }
  else
    cout << "You did not enter a letter." << endl;
  return 0;
}
```