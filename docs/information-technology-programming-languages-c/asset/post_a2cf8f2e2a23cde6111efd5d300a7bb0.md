
Returns: c if available, otherwise traits::eof().

```
basic_istream<charT, traits>& get(char_type& c);
```

Effects: Behaves as an unformatted input function (as described above). After constructing a sentry object, extracts a character, if one is available, and assigns it to c. 311) Otherwise, the function calls setstate(failbit) (which may throw ios_base::failure (30.5.5.4)).

Returns: *this.

```
basic_istream<charT, traits>& get(char_type* s, streamsize n, char_type delim);
```

Effects: Behaves as an unformatted input function (as described above). After constructing a sentry object, extracts characters and stores them into successive locations of an array whose first element is designated by s. 312) Characters are extracted and stored until any of the following occurs:

- n is less than one or n - 1 characters are stored;
- end-of-file occurs on the input sequence (in which case the function calls setstate(eofbit));
- traits::eq(c, delim) for the next available input character c (in which case c is not extracted).

If the function stores no characters, it calls setstate(failbit) (which may throw ios_base::failure (30.5.5.4)). In any case, if n is greater than zero then it stores a null character into the next successive location of the array.

Returns: *this.

```
basic_istream<charT, traits>& get(char_type* s, streamsize n);
```

Effects: Calls get(s, n, widen('\n')).

Returns: Value returned by the call.

```
basic_istream<charT, traits>& get(basic_streambuf<char_type, traits>& sb, char_type delim);
```

Effects: Behaves as an unformatted input function (as described above). After constructing a sentry object, extracts characters and inserts them in the output sequence controlled by sb. Characters are extracted and inserted until any of the following occurs:

- end-of-file occurs on the input sequence;
- inserting in the output sequence fails (in which case the character to be inserted is not extracted);
- traits::eq(c, delim) for the next available input character c (in which case c is not extracted);
- an exception occurs (in which case the exception is caught but not rethrown).

If the function inserts no characters, it calls setstate(failbit), which may throw ios_base::failure (30.5.5.4).

Returns: *this.

```
basic_istream<charT, traits>& get(basic_streambuf<char_type, traits>& sb);
```

Effects: Calls get(sb, widen('\n')).

Returns: Value returned by the call.

```
basic_istream<charT, traits>& getline(char_type* s, streamsize n, char_type delim);
```

Effects: Behaves as an unformatted input function (as described above). After constructing a sentry object, extracts characters and stores them into successive locations of an array whose first element is designated by s. 315 Characters are extracted and stored until one of the following occurs:

- end-of-file occurs on the input sequence (in which case the function calls setstate(eofbit));
- traits::eq(c, delim) for the next available input character c (in which case the input character is extracted but not stored); 314
- n is less than one or n - 1 characters are stored (in which case the function calls setstate(failbit)).

These conditions are tested in the order shown. 315

If the function extracts no characters, it calls setstate(failbit) (which may throw ios_base::failure (30.5.5.4)). 316

In any case, if n is greater than zero, it then stores a null character (using charT()) into the next successive location of the array.

Returns: *this.

311) Note that this function is not overloaded on types signed char and unsigned char.
312) Note that this function is not overloaded on types signed char and unsigned char.

## Example

```
#include <ostream>

int main() {
    using namespace std;
    const int line_buffer_size = 100;
    char buffer[line_buffer_size];
    int line_number = 0;
    while (cin.getline(buffer, line_buffer_size, '\n') || cin.gcount()) {
        int count = cin.gcount();
        if (cin.eof())
            cout << "Partial final line"; // cin.fail() is false
        else if (cin.fail()) {
            cout << "Partial long line";
            cin.clear(cin.rdstate() & ~ios_base::failbit);
        } else {
            count--; // Don't include newline in count
            cout << "Line " << ++line_number;
        }
        cout << " (" << count << " chars): " << buffer << endl;
    }
}
— end example
```

```
basic_istream<charT, traits>& getline(char_type* s, streamsize n);
```

Returns: getline(s, n, widen('\n'))

```
basic_istream<charT, traits>& ignore(streamsize n = 1, int_type delim = traits::eof());
```

Effects: Behaves as an unformatted input function (as described above). After constructing a sentry object, extracts characters and discards them. Characters are extracted until any of the following occurs:

- n != numeric_limits<streamsize>::max() and n characters have been extracted so far;
- end-of-file occurs on the input sequence (in which case the function calls setstate(eofbit), which may throw ios_base::failure (30.5.5.4));
- traits::eq_int_type(traits::to_int_type(c), delim) for the next available input character c (in which case c is extracted).

Remarks: The last condition will never occur if traits::eq_int_type(delim, traits::eof()). Returns: *this.

315) Note that this function is not overloaded on types signed char and unsigned char
314) Since the final input character which exactly fills the buffer, is not counted in the gcount(), even though it is not stored.
315) This allows an input line which exactly fills the buffer, without setting failbit. This is different behavior than the historical AT&T implementation
316) This implies an empty input line will not cause failbit to be set.

```
int_type peek();
```

Effects: Behaves as an unformatted input function (as described above). After constructing a sentry object, reads but does not extract the current input character.

Returns: traits::eof() if good() is false. Otherwise, returns rdbuf()->sgetc().

```
basic_istream<charT, traits>& read(char_type* s, streamsize n);
```

Effects: Behaves as an unformatted input function (as described above). After constructing a sentry object, if !good() calls setstate(failbit) which may throw an exception, and return. Otherwise extracts characters and stores them into successive locations of an array whose first element is designated by s. Characters are extracted and stored until either of the following occurs:

- n characters are stored;
- end-of-file occurs on the input sequence (in which case the function calls setstate(failbit | eofbit), which may throw ios_base::failure (30.5.5.4)).

Returns: *this.

```
streamsize readsome(char_type* s, streamsize n);
```

Effects: Behaves as an unformatted input function (as described above). After constructing a sentry object, if !good() calls setstate(failbit) which may throw an exception, and return. Otherwise extracts characters and stores them into successive locations of an array whose first element is designated by s. If rdbuf()->in_avail() == -1, calls setstate(eofbit) (which may throw ios_base::failure (30.5.5.4)), and extracts no characters:

- If rdbuf()->in_avail() == 0, extracts no characters
- If rdbuf()->in_avail() > 0, extracts min(rdbuf()->in_avail(), n)).

Returns: The number of characters extracted.

```
basic_istream<charT, traits>& putback(char_type c);
```

Effects: Behaves as an unformatted input function (as described above), except that the function first clears eofbit. After constructing a sentry object, if !good() calls setstate(failbit) which may throw an exception, and return. If rdbuf() is not null, calls rdbuf()->sputbackc(c). If rdbuf() is null, or if sputbackc() returns traits::eof(), calls setstate(badbit) (which may throw ios_base::failure (30.5.5.4)). [Note: This function extracts no characters, so the value returned by the next call to gcount() is 0. — end note]

Returns: *this.

```
basic_istream<charT, traits>& unget();
```

Effects: Behaves as an unformatted input function (as described above), except that the function

317) Note that this function is not overloaded on types signed char and unsigned char.
