# DISPLAY 8.8 Palindrome Testing Program (part 3 of 3)

```
for (int i = 0; i < s_length; i++)
{
    string a_char = s.substr(i,1); //A one-character string
    int location = punct.find(a_char, 0);
    //Find location of successive characters
    //of src in punct.
    if (location < 0 || location >= punct_length)
    no_punct = no_punct + a_char; //a_char not in punct, so keep it
    }
return no_punct;
}
//uses functions make_lower, remove_punct
bool isPal(const string& s)
{
    string punct(".;:?!\"-"); //includes a blank
    string str(s);
    str = make_lower(str);
    string lower_str = remove_punct(str, punct);
    return (lower_str == reverse(lower_str));
}
```

# Sample Dialogue

> Enter a candidate for palindrome test
> followed by pressing Return.
> Madam, I'm Adam.
> "Madam, I'm Adam." is a palindrome.

# Sample Dialogue

> Enter a candidate for palindrome test
> followed by pressing Return.
> Radar
> "Radar" is a palindrome.

# Sample Dialogue

> Enter a candidate for palindrome test
> followed by pressing Return.
> Am I a palindrome?
> "Am I a palindrome?" is not a palindrome.