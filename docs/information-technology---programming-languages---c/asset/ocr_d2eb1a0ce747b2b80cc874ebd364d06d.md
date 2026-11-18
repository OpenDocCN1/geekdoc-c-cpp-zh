— end-of-file occurs on the input sequence (in which case the function calls setstate(eofbit)); — traits::eq(c, delim) for the next available input character c (in which case c is not extracted).

9 If the function stores no characters, it calls setstate(failbit) (which may throw ios_base::failure (27.5.5.4)). In any case, if n is greater than zero it then stores a null character into the next successive location of the array.

10 Returns: *this.

```
basic_istream<charT,traits>& get(char_type* s, streamsize n)
```

11 Effects: Calls get(s,n,widen('\n'))

12 Returns: Value returned by the call.

```
basic_istream<charT,traits>& get(basic_streambuf<char_type,traits>& sb, char_type delim );
```

13 Effects: Behaves as an unformatted input function (as described in 27.7.2.3, paragraph 1). After constructing a sentry object, extracts characters and inserts them in the output sequence controlled by sb. Characters are extracted and inserted until any of the following occurs: — end-of-file occurs on the input sequence; — inserting in the output sequence fails (in which case the character to be inserted is not extracted); — traits::eq(c, delim) for the next available input character c (in which case c is not extracted); — an exception occurs (in which case the exception is caught but not rethrown).

14 If the function inserts no characters, it calls setstate(failbit), which may throw ios_base::failure (27.5.5.4).

15 Returns: *this.

```
basic_istream<charT,traits>& get(basic_streambuf<char_type,traits>& sb);
```

16 Effects: Calls get(sb, widen('\n'))

17 Returns: Value returned by the call.

```
basic_istream<charT,traits>& getline(char_type* s, streamsize n, char_type delim);
```

18 Effects: Behaves as an unformatted input function (as described in 27.7.2.3, paragraph 1). After constructing a sentry object, extracts characters and stores them into successive locations of an array whose first element is designated by s.319) Characters are extracted and stored until one of the following occurs: 1. end-of-file occurs on the input sequence (in which case the function calls setstate(eofbit)); 2. traits::eq(c, delim) for the next available input character c (in which case the input character is extracted but not stored);320) 3. n is less than one or n – 1 characters are stored (in which case the function calls setstate(failbit)).

319) Note that this function is not overloaded on types signed char and unsigned char. 320) Since the final input character is “extracted,” it is counted in the gcount(), even though it is not stored.

# § 27.7.2.3