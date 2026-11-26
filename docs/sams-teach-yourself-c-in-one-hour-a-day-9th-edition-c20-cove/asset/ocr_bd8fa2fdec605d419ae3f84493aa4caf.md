Character[7] is: t
Character[8] is: r
Character[9] is: i
Character[10] is: n
Character[11] is: g

The char* representation of the string is: Hello String

# Analysis

This code displays multiple ways of accessing the contents of a string. Iterators are important in the sense that many of a string's member function return their results in the form of iterators. Lines 11 through 17 display the characters in a string using array-like semantics via the subscript operator ([]), which is implemented by the std::string class. Note that with this operator, you need to supply the offset, as shown in Line 16. Therefore, it is important that you not cross the bounds of the string; that is, you do not read a character at an offset beyond the length of the string. Lines 24 through 30 also print the content of the string character by character—but using iterators.

# Tip

Listing 16.2 smartly avoids the tedious iterator declaration in Line 24 by using the keyword auto, thereby telling the compiler to determine the type of iterator charLocator using the return value of std::string::cbegin(). If you were to explicitly program the type, the same line would appear as follows:

```
25: for(string::const_iterator charLocator = stlString.cbegin
26:      charLocator != stlString.cend();
27:      +charLocator )
28: {
29:     cout << "Character["<<charOffset++ << "] is: ";
30:     cout << *charLocator << endl;
31: }
```

# Concatenating One String to Another

String concatenation can be achieved by using either the += operator or the append() member function:

```
string sampleStr1("Hello");
string sampleStr2(" String! ");
sampleStr1 += sampleStr2; // use std::string::operator+=
// alternatively use std::string::append()
```