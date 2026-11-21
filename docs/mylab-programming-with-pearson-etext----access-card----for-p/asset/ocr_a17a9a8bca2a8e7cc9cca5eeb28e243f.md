# PROGRAMMING EXAMPLE Palindrome Testing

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

# DISPLAY 8.8 Palindrome Testing Program (part 1 of 3)

```
1 //Test for palindrome property.
2
3 #include <iostream>
4 #include <string>
5 #include <cctype>
6 using namespace std;
7
8 void swap (char& v1, char& v2);
9 //Interchanges the values of v1 and v2.
10
11 string reverse(const string& s);
12 //Returns a copy of s but with characters in reverse order.
13
14 string remove_punct(const string& s, const string& punct);
15 //Returns a copy of s with any occurrences of characters
16 //in the string punct removed.
17
18 string make_lower(const string& s);
19 //Returns a copy of s that has all uppercase
20 //characters changed to lowercase, other characters unchanged.
21
22 bool is_pal(const string& s);
23 //Returns true if s is a palindrome, false otherwise.
24
25 int main( )
26 {
27 string str;
```