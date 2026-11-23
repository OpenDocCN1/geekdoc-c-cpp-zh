# # PROGRAMMING EXAMPLE Palindrome Testing

A palindrome is a string that reads the same front to back as it does back to front. The program in Display 8.8 tests an input string to see if it is a palindrome. Our palindrome test will disregard all spaces and punctuations and will consider upper- and lowercase versions of a letter to be the same when deciding if something is a palindrome. Some palindrome examples are as follows:

+   - Able was I ere I saw Elba.
+   - I Love Me, Vol. I.
+   - Madam, I'm Adam.
+   - A man, a plan, a canal, Panama.
+   - Rats live on no evil star.
+   - radar
+   - deed
+   - mom
+   - racecar

The remove_punct function is of interest in that it uses the string member functions substr and find. The member function substr extracts a substring of the calling object, given the position and length of the desired substring.

# ## DISPLAY 8.8 Palindrome Testing Program (part 1 of 3)

```
//Test for palindrome property.
#include <iostream>
#include <string>
#include <cctype>
using namespace std;
void swap (char& v1, char& v2);
//Interchanges the values of v1 and v2.
string reverse(const string& s);
//Returns a copy of s but with characters in reverse order.
string remove_punct(const string& s, const string& punct);
//Returns a copy of s with any occurrences of characters
//in the string punct removed.
string make_lower(const string& s);
//Returns a copy of s that has all uppercase
//characters changed to lowercase, other characters unchanged.
bool is_pal(const string& s);
//Returns true if s is a palindrome, false otherwise.
int main( )
{
    string str;
```