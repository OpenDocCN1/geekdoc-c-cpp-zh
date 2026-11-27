```
size_t converted() const noexcept;
state_type state() const;

private:
    byte_string byte_err_string; // exposition only
    wide_string wide_err_string; // exposition only
    Codecvt cvtptr; // exposition only
    state_type cvstate; // exposition only
    size_t cvcount; // exposition only
};
```

2 The class template describes an object that controls conversions between wide string objects of class basic_string<Elem, char_traits<Elem>, Wide_alloc>() and byte string objects of class basic_string<char, char_traits<char>, Byte_alloc>(). The class template defines the types wide_string and byte_string as synonyms for these two types. Conversion between a sequence of Elem values (stored in a wide_string object) and multibyte sequences (stored in a byte_string object) is performed by an object of class Codecvt, which meets the requirements of the standard code-conversion facet codecvt<Elem, char, mbstate_t>.

3 An object of this class template stores:

+   (3.1) — byte_err_string — a byte string to display on errors
+   (3.2) — wide_err_string — a wide string to display on errors
+   (3.3) — cvtptr — a pointer to the allocated conversion object (which is freed when the wstring_convert object is destroyed)
+   (3.4) — cvstate — a conversion state object
+   (3.5) — cvcount — a conversion count

```
using byte_string = basic_string<char, char_traits<char>, Byte_alloc>;
```

4 The type shall be a synonym for basic_string<char, char_traits<char>, Byte_alloc>

```
size_t converted() const noexcept;
```

5 Returns: cvcount.

```
wide_string from_bytes(char byte);
wide_string from_bytes(const char* ptr);
wide_string from_bytes(const byte_string& str);
wide_string from_bytes(const char* first, const char* last);
```

6 Effects: The first member function shall convert the single-element sequence byte to a wide string. The second member function shall convert the null-terminated sequence beginning at ptr to a wide string. The third member function shall convert the sequence stored in str to a wide string. The fourth member function shall convert the sequence defined by the range [first, last) to a wide string.

7 In all cases:

+   (7.1) — If the cvstate object was not constructed with an explicit value, it shall be set to its default value (the initial conversion state) before the conversion begins. Otherwise it shall be left unchanged.
+   (7.2) — The number of input elements successfully converted shall be stored in cvcount.

8 Returns: If no conversion error occurs, the member function shall return the converted wide string. Otherwise, if the object was constructed with a wide-error string, the member function shall return the wide-error string. Otherwise, the member function throws an object of class range_error.