```
cout << "\\n\\ncl after replacing all 10s in a2:\\n ";
copy( cl.cbegin(), cl.cend(), output );
array< int, SIZE > a3( init ); // initialize with copy of init
cout << "\\n\\na3 before replacing values greater than 9:\\n ";
copy( a3.cbegin(), a3.cend(), output );
// replace values greater than 9 in a3 with 100
replace_if( a3.begin(), a3.end(), greater9, 100 );
cout << "\\n\\na3 after replacing all values greater"
   << "\\nthan 9 with 100s:\\n ";
copy( a3.cbegin(), a3.cend(), output );
array< int, SIZE > a4( init ); // initialize with copy of init
array< int, SIZE > c2; // instantiate c2
cout << "\\n\\na4 before replacing all values greater "
   << "\\nthan 9 and copying:\\n ";
copy( a4.cbegin(), a4.cend(), output );
// copy a4 to c2, replacing elements greater than 9 with 100
replace_copy_if( a4.cbegin(), a4.cend(), c2.begin(), greater9, 100 );
cout << "\\n\\nc2 after replacing all values greater than 9 in v4:\\n ";
copy( c2.cbegin(), c2.end(), output );
cout << endl;
} // end main
// determine whether argument is greater than 9
bool greater9( int x )
{
   return x > 9;
} // end function greater9
```

```
a1 before replacing all 10s:
10 2 10 4 16 6 14 8 12 10
10 2 10 4 16 6 14 8 12 100s:
100 2 100 4 16 6 14 8 12 100

a2 before replacing all 10s and copying:
10 2 10 4 16 6 14 8 12 10
c1 after replacing all 10s in a2:
100 2 100 4 16 6 14 8 12 100

a3 before replacing all values greater than 9:
10 2 10 4 16 6 14 8 12 10
a3 after replacing all values greater
than 9 with 100s:
100 2 100 4 100 6 100 8 100 100

a4 before replacing all values greater than 9 and copying:
10 2 10 4 16 6 14 8 12 10
c2 after replacing all values greater than 9 in a4:
100 2 100 4 100 6 100 8 100 100
```