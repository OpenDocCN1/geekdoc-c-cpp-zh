characters from *this and failbit is on in exceptions() (27.5.5.4), then the caught exception is rethrown.

16 Returns: *this.

# 27.7.2.3 Unformatted input functions [istream.unformatted]

1 Each unformatted input function begins execution by constructing an object of class sentry with the default argument noskipws (second) argument true. If the sentry object returns true, when converted to a value of type bool, the function endeavors to obtain the requested input. Otherwise, if the sentry constructor exits by throwing an exception or if the sentry object returns false, when converted to a value of type bool, the function returns without attempting to obtain any input. In either case the number of extracted characters is set to 0; unformatted input functions taking a character array of non-zero size as an argument shall also store a null character (using charT()) in the first location of the array. If an exception is thrown during input then ios::badbit is turned on316) in *this's error state. (Exceptions thrown from basic_ios<>::clear() are not caught or rethrown.) If (exceptions()&badbit) != 0 then the exception is rethrown. It also counts the number of characters extracted. If no exception has been thrown it ends by storing the count in a member object and returning the value specified. In any event the sentry object is destroyed before leaving the unformatted input function.

```
streamsize gcount() const;
```

2 Effects: None. This member function does not behave as an unformatted input function (as described in 27.7.2.3, paragraph 1).

3 Returns: The number of characters extracted by the last unformatted input member function called for the object.

```
int_type get();
```

4 Effects: Behaves as an unformatted input function (as described in 27.7.2.3, paragraph 1). After constructing a sentry object, extracts a character c, if one is available. Otherwise, the function calls setstate(failbit), which may throw ios_base::failure (27.5.5.4).

5 Returns: c if available, otherwise traits::eof().

```
basic_istream<charT,traits>& get(char_type& c);
```

6 Effects: Behaves as an unformatted input function (as described in 27.7.2.3, paragraph 1). After constructing a sentry object, extracts a character, if one is available, and assigns it to c.317) Otherwise, the function calls setstate(failbit) (which may throw ios_base::failure (27.5.5.4)).

7 Returns: *this.

```
basic_istream<charT,traits>& get(char_type* s, streamsize n, char_type delim );
```

8 Effects: Behaves as an unformatted input function (as described in 27.7.2.3, paragraph 1). After constructing a sentry object, extracts characters and stores them into successive locations of an array whose first element is designated by s.318 Characters are extracted and stored until any of the following occurs:

+   — n is less than one or n – 1 characters are stored;

316) This is done without causing an ios::failure to be thrown. 317) Note that this function is not overloaded on types signed char and unsigned char. 318) Note that this function is not overloaded on types signed char and unsigned char.

§ 27.7.2.3