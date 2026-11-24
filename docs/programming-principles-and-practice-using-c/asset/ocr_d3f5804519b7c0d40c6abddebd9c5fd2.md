```
int last = s.length()-1;        // index of last letter
while (first < last) {          // we haven't reached the middle
    if (s[first]!=s[last]) return false;  // mismatch
    ++first;                    // move forward
    --last;                     // move backward
}
return true;
}
```

We return true if we reach the middle without finding a difference. We suggest that you look at this code to convince yourself that it is correct when there are no letters in the string, just one letter in the string, an even number of letters in the string, and an odd number of letters in the string. Of course, we should not just rely on logic to see that our code is correct. We should also test. We can exercise is_palindrome() like this:

```
int main()
{
    string s;
    while (cin>>s) {
        cout << s << " is ";
        if (!is_palindrome(s)) cout << " not ";
        cout << " a palindrome\n";
    }
}
```

Basically, the reason we are using a string is that “strings are good for dealing with words.” It is simple to read a whitespace-separated word into a string, and a string knows its size. Had we wanted to test is_palindrome() with strings containing whitespace, we could have read using getline() (§11.5). That would have shown ah ha and as djfjla ua to be palindromes.

# 18.6.2 Palindromes using arrays

What if we didn’t have strings (or vectors), so that we had to use an array to store the characters? Let’s see:

```
bool is_palindrome(const char s[], int n)
// s points to the first character of an array of n characters
{
    int first = 0;          // index of first letter
    int last = n - 1;       // index of last letter
```