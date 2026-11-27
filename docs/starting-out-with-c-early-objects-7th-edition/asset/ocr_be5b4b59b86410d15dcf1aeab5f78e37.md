# ## The MyString Class

The MyString class defined in this section is an abstract data type for handling strings. It is similar to the string class provided by the C++ string library provided by the Standard Template Library.

+   - Strings are dynamically allocated for any string stored in a MyString object. The programmer using this class doesn't need to be concerned with how large to make an array.
+   - Strings may be assigned to a MyString object with the = operator. The programmer doesn't have to call the strcpy function.
+   - One string may be concatenated to another with the += operator. This eliminates the need for the strcat function.
+   - Strings may be tested for equality with the == operator. The programmer using this class doesn't have to call the strcmp function.

The following program listings show the class implementation.

# ## Contents of myString.h