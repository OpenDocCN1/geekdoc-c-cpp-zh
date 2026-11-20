You could extend this example to change the value of `letter` if it contains the value `'A'`:

```
if('A' == letter)
{
    cout << "The first capital, alphabetically speaking.";
    letter = 'a';
}
```

The block of statements that is controlled by the `if` statement is delimited by the curly braces. Here you execute the statements in the block only if the condition `('A' == letter)` evaluates to true. Without the braces, only the first statement would be the subject of the `if`, and the statement assigning the value `'a'` to `letter` would always be executed. Note that there is a semicolon after each of the statements in the block, but not after the closing brace at the end of the block. There can be as many statements as you like within the block. Now, as a result of `letter` having the value `'A'`, you change its value to `'a'` after outputting the same message as before. If the condition returns false, neither of these statements is executed.

# Nested if Statements

The statement to be executed when the condition in an `if` statement is true can also be an `if`. This arrangement is called a nested `if`. The condition for the inner `if` is only tested if the condition for the outer `if` is true. An `if` that is nested inside another can also contain a nested `if`. You can generally continue nesting `if`s one inside the other like this for as long as you know what you are doing.

# TRY IT OUT Using Nested Ifs

The following is a working example of the nested `if`.

```
// Ex3_01.cpp
// A nested if for demonstration
#include <iostream>
using std::cin;
using std::cout;
using std::endl;

int main()
{
   char letter(0);       // Store input in here
   cout << endl
        << "Enter a letter: ";   // Prompt for the input
   cin >> letter;         // then read a character
   if(letter >= 'A')      // Test for 'A' or larger
   {
      if(letter <= 'Z')   // Test for 'Z' or smaller
      {
         cout << endl
              << "You entered a capital letter."
              << endl;
      }
   }
```