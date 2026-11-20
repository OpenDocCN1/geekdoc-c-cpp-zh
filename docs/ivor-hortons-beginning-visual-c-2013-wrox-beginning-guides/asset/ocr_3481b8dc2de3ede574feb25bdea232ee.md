> NOTE When you are comparing a variable to a constant of some kind using the == operator, it is a good idea to write the constant on the left of the == operator, as in 'a' == letter. That way, if you accidentally write 'a' = letter, you will get an error message from the compiler. If you write letter = 'a', this is perfectly legal, though not what you intended, and no error message will be produced.

You could extend this example to change the value of letter if it contains the value 'A':

```
if('A' == letter)
{
    cout << "The first capital, alphabetically speaking.";
    letter = 'a';
}
```

The block of statements that is controlled by the if statement is delimited by the curly braces. You execute the statements in the block only if the condition ('A' == letter) evaluates to true. Without the braces, only the first statement would be the subject of the if, and the statement assigning the value 'a' to letter would always be executed. Note that there is a semicolon after each of the statements in the block, but not after the closing brace at the end of the block. There can be as many statements as you like within a block. Now, as a result of letter having the value 'a', you change its value to 'a' after outputting the same message as before. If the condition returns false, neither of these statements is executed.

# Nested if Statements

The statement to be executed when the condition in an if statement is true can also be an if. This arrangement is called a nested if. The condition for the inner if is only tested if the condition for the outer if is true. An if that is nested inside another can also contain a nested if. You can generally continue nesting ifs one inside the other like this for as long as you still know what you are doing.

# TRY IT OUT Using Nested ifs

The following is a working example of the nested if:

```
// Ex3_01.cpp
// A nested if for demonstration
#include <iostream>
using std::cin;
using std::cout;
using std::endl;

int main()
{
    char letter {};    // Store input in here
```