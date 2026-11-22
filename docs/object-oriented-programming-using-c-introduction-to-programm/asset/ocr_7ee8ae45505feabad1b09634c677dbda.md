A two-element Book array uses the Book class shown in Figure 11-25. The two Book objects receive values through the setBook() function.

A four-element Client array uses the Client class shown in Figure II-26. The Client objects receive values through the setClient() function.

```
int main()
{
    int arraySize;

    // Declare and assign values to four kinds of arrays
    int someInts[] = { 12, 34, 55 };
    double someDoubles[] = { 11.11, 23.44, 44.55, 123.66 };
    Book someBooks[2];
    someBooks[0].setBook( "The Shining", 12.99 );
    someBooks[1].setBook( "Carrie", 6.99 );
    Client someClients[4];
    someClients[0].setClient( "Harris", 123.55 );
    someClients[1].setClient( "Baker", 2155.77 );
    someClients[2].setClient( "Howard", 33.88 );
    someClients[3].setClient( "Silvers", 5123.99 );

    // Calculate size and create array objects
    arraySize = sizeof( someInts ) / sizeof( someInts[ 0 ] );
    Array< int > arrayOfIntegers( someInts, arraySize );
    arraySize = sizeof( someDoubles ) / sizeof( someDoubles[ 0 ] );
    Array< double > arrayOfDoubles( someDoubles, arraySize );
    arraySize = sizeof( someBooks ) / sizeof( someBooks[ 0 ] );
    Array< Book > arrayOfBooks( someBooks, arraySize );
    arraySize = sizeof( someClients ) / sizeof( someClients[ 0 ] );
    Array< Client > arrayOfClients( someClients, arraySize );

    // Use showList with each Array
    arrayOfIntegers.showList();
    arrayOfDoubles.showList();
    arrayOfBooks.showList();
    arrayOfClients.showList();

    // Use showFirst with each Array
    arrayOfIntegers.showFirst();
    arrayOfDoubles.showFirst();
    arrayOfBooks.showFirst();
    arrayOfClients.showFirst();

    return 0;
}
```

Figure 11-27 Program using the Array container class

Second, a size is calculated for each type of array, then an Array container object is created using each of the four array types and a correct size value. Third, the Array container class function showList() is called with each Array type. The first part of Figure 11-28 shows each Array is displayed correctly—three integers, four doubles, two Books, and four Clients. Finally, in the last part of the output in Figure 11-28, the Array function showFirst() is called with each Array type.