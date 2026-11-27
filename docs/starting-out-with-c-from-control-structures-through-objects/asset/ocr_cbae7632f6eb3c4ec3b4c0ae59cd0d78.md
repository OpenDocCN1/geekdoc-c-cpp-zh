```
// Array of products
char products[ NUM_PRODS ][ LENGTH ] =
   { "TV327 31-inch Television",
     "CD257 CD Player",
     "TA677 Answering Machine",
     "CS109 Car Stereo",
     "PC955 Personal Computer" };

char lookUp[ LENGTH ];    // To hold user's input
char *strPtr = NULL;    // To point to the found product
int index;    // Loop counter

// Prompt the user for a product number.
cout << "\nProduct Database\n\n";
cout << "Enter a product to search for: ";
cin.getline( lookUp, LENGTH );

// Search the array for a matching substring
for ( index = 0; index < NUM_PRODS; index++ )
{
   strPtr = strstr( products[ index ], lookUp );
   if ( strPtr != NULL )
      break;
}

// If a matching substring was found, display the product info.
if ( strPtr != NULL )
   cout << products[ index ] << endl;
else
   cout << "No matching product was found.\n";

return 0;
}
```

**Program Output with Example Input Shown in Bold**
Product Database
Enter a product to search for: CS [Enter]
CS109 Car Stereo

**Program Output with Different Example Input Shown in Bold**
Product Database
Enter a product to search for: AB [Enter]
No matching product was found.

Table 10-3 summarizes the string-handling functions discussed here, as well as the strcspn function that was discussed in Chapter 4. (All the functions listed require the cstring header file.)

In Program 10-6, the for loop in lines 30 through 35 cycles through each C-string in the array calling the following statement

```
strPtr = strstr( prods[ index ], lookUp );
```