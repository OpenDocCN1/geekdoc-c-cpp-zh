```
metnode n("$ idabook", 0, true);    //create the metnode if it doesn't exist
swal t index = 1000;    //swal_t is a 32 bit type, this example uses 32-bit indexes
ulong value = 0x12345678;
n.al1set(index, value);    //store value into the 'A' array at index
value = n.al1val(index);    //retrieve value from the 'A' array at index
n.al1set(index, value, (char)3);  //store into array 3
value = n.al1val(index, (char)3); //read from array 3
```

> Listing 16.2: Accessing metnode alhvals

In this example, you see a pattern that will be repeated for other types of metnode values, namely, the use of an XXset function (in this case, alset) to store a value into a metnode and an XXval function (in this case, alval) to retrieve a value from a metnode. If we want to store integers into arrays using 8-bit index values, we need to use slightly different functions, as shown in the next example.

```
metnode n("$ idabook", 0, true);
uchar index = 80;         //this example uses 8-bit index values
ulong value = 0x87654321;
n.al1set_id8(index, value, 'A');  //store, no default tags with xxx_id8x functions
value = n.al1val_id8(index, 'A'); //retrieve value from the 'A' array at index
n.al1set_id8(index, value, (char)3);  //store into array 3
value = n.al1val_id8(index, (char)3); //read from array 3
```

Here you see that the general rule of thumb for the use of 8-bit index values is to use a function with an _id8x suffix. Also note that none of the _id8x functions provide default values for the array tag parameter.

Supvals represent the most versatile means of storing and retrieving data in metnodes. Supvals represent data of arbitrary size, from 1 byte to a maximum of 1,024 bytes. When using 32-bit index values, the default array for storing and retrieving supvals is the 'S' array. Again, however, supvals can be stored into any of the 256 available arrays by specifying an appropriate array tag value. Strings are a common form of arbitrary length data and as such are afforded special handling in supval manipulation functions. The code in Listing 16.3 provides examples of storing supvals into a metnode.

```
metnode n("$ idabook", 0, true);    //create the metnode if it doesn't exist

char *string_data = "example supval string data";
char binary_data[] = {0xf6, 0x4c, 0x4e, 0xc7, 0x90, 0x00, 0x13, 0x8a,
                    0x33, 0x19, 0x21, 0xe5, 0xa8, 0x3d, 0xa1, 0x95};

//store binary_data into the 'S' array at index 1000, we must supply a
//pointer to data and the size of the data
n.ssupset(1000, binary_data, sizeof(binary_data));

//store string_data into the 'S' array at index 1001. If no size is supplied,
//or size is zero, the data size is computed as: strlen(data) + 1
n.ssupset(1001, string_data);
```