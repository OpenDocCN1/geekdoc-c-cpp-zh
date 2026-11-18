```
charT v[1] = { ct.widen('v') };
charT class_type x = lookup_classname(v, v+1);
return (ffx) == x;
} else {
return false;
}
}
```

[Example:

```
regex_traits<charT> t;
string d("d");
string u("upper");
regex_traits<char>::char_class_type f;
f = t.lookup_classname(d.begin(), d.end());
f |= t.lookup_classname(u.begin(), u.end());
ctype_base::mask m = convert<charT>() == ctype_base::digit|ctype_base::upper
```

— end example ] [Example:

```
regex_traits<charT> t;
string v("v");
regex_traits<charT>::char_class_type f;
f = t.lookup_classname(v.begin(), v.end());
t.istype('A', f); // returns true
t.istype(' ', f); // returns true
t.istype(' ', f); // returns false
```

— end example ]

int value(charT ch, int radix) const;

+   13 Requires: The value of radix shall be 8, 10, or 16.

+   14 Returns: the value represented by the digit ch in base radix if the character ch is a valid digit in base radix; otherwise returns -1.

locale_type imbue(locale_type loc);

+   15 Effects: Imbues this with a copy of the locale loc. [Note: Calling imbue with a different locale than the one currently in use invalidates all cached data held by *this. — end note]

+   16 Returns: if no locale has been previously imbued then a copy of the global locale in effect at the time of construction of *this, otherwise a copy of the last argument passed to imbue.

+   17 Postconditions: getloc() == loc.

locale_type getloc() const;

+   18 Returns: if no locale has been imbued then a copy of the global locale in effect at the time of construction of *this, otherwise a copy of the argument passed to imbue.

# 31.8 Class template basic_regex [re.regex]

+   1 For a char-like type charT, specializations of class template basic_regex represent regular expressions constructed from character sequences of charT characters. In the rest of 31.8, charT denotes a given char-like type. Storage for a regular expression is allocated and freed as necessary by the member functions of class basic_regex.

+   2 Objects of type specialization of basic_regex are responsible for converting the sequence of charT objects to an internal representation. It is not specified what form this representation takes, nor how it is accessed by algorithms that operate on regular expressions. [Note: Implementations will typically declare some function templates as friends of basic_regex to achieve this — end note]