```
11 friend std::ostream &operator<<( std::ostream &, const PhoneNumber & );
12 friend std::istream &operator>>( std::istream &, PhoneNumber & );
13 private:
14 std::string areaCode; // 3-digit area code
15 std::string exchange; // 3-digit exchange
16 std::string line; // 4-digit line
17 }; // end class PhoneNumber
18
19 #endif
```

# Fig. 10.3 | PhoneNumber class with overloaded stream insertion and stream extraction operators as friend functions: (Part 2 of 2).

```
1 // Fig. 10.4: PhoneNumber.cpp
2 // Overloaded stream insertion and stream extraction operators
3 // for class PhoneNumber.
4 #include <iostream>
5 #include "PhoneNumber.h"
6 using namespace std;
7
8 // overloaded stream insertion operator; cannot be
9 // a member function if we would like to invoke it with
10 // cout << somePhoneNumber;
11 ostream &operator<<( ostream &output, const PhoneNumber &number )
12 {
13 output << "(" << number.areaCode << ") "
14 << number.exchange << "-" << number.line;
15 return output; // enables cout << a << b << c;
16 } // end function operator<<
17
18 // overloaded stream extraction operator; cannot be
19 // a member function if we would like to invoke it with
20 cin >> somePhoneNumber;
21 istream &operator>>( istream &input, PhoneNumber &number )
22 {
23 input.ignore(); // skip (
24 input >> setw( 3 ) >> number.areaCode; // input area code
25 input.ignore( 2 ); // skip ) and space
26 input >> setw( 3 ) >> number.exchange; // input exchange
27 input.ignore(); // skip dash (-)
28 input >> setw( 4 ) >> number.line; // input line
29 return input; // enables cin >> a >> b >> c;
30 } // end function operator>>
```

# Fig. 10.4 | Overloaded stream insertion and stream extraction operators for class PhoneNumber.

```
1 // Fig. 10.5: fig10_05.cpp
2 // Demonstrating class PhoneNumber's overloaded stream insertion
3 // and stream extraction operators.
4 #include <iostream>
```

# Fig. 10.5 | Overloaded stream insertion and stream extraction operators. (Part 1 of 2)