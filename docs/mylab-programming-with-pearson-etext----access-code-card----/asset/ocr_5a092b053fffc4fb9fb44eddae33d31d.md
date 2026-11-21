# 22.2

```
a) struct Part
{
   int partNumber;
   char partName[ 26 ];
};
b) typedef Part * PartPtr;
c) Part a;
   Part b[ 10 ];
   Part *ptr;
d) cin >> a.partNumber >> a.partName;
e) b[ 3 ] = a;
f) ptr = b;
g) cout << ( ptr + 3 )->partNumber << ' '
   << ( ptr + 3 )->partName << endl;
```

# 22.3

```
a) c = toupper( c );
b) cout << "\'" << c << "\' \"" << ""
   << ( isdigit( c ) ? "is a" : "is not a" )
   << " digit" << endl;
c) cout << atoi( "1234567" ) << endl;
d) cout << "\'\\" << c << "\n";
   << ( iscntrl( c ) ? "is a" : "is not a" )
   << " control character" << endl;
e) ptr = strchr( s1, 'c' );
f) out << atoi( "6.63582" ) << endl;
g) cout << "\'" << c << "\' \"" << ""
   << ( isalpha( c ) ? "is a" : "is not a" )
   << " letter" << endl;
h) ptr = strstr( s1, s2 );
i) cout << "\'" << c << "\' \"" << ""
   << ( isprint( c ) ? "is a" : "is not a" )
   << " printing character" << endl;
j) ptr = strpbrk( s1, s2 );
k) ptr = strchr( s1, c );
l) cout << atoi( "-21" ) << endl;
```

# Exercises

# 22.4

(Defining Structures) Provide the definition for each of the following structures:
a) Structure Inventory, containing character array partName[ 30 ], integer partNumber, floating-point price, integer stock and integer reorder.
b) A structure called Address that contains character arrays streetAddress[ 25 ], city[ 20 ], state[ 3 ] and zipCode[ 9 ].
c) Structure Date, containing arrays firstName[ 15 ] and lastName[ 15 ] and variable homephone of type struct Phone from part (b).
d) Structure Test, containing 16 bit fields with widths of 1 bit. The names of the bit fields are the letters a to p.

# 22.5

(Card Shuffling and Dealing) Modify Fig. 22.14 to shuffle the cards using the shuffle algorithm in Fig. 22.3. Print the resulting deck in two-column format. Precede each card with its color.