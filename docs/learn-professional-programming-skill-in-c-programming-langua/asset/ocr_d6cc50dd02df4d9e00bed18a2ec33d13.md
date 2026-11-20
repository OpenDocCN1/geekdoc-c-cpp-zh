ios_base class and the ios class are inherited in this class and also various member functions are declared in this class for formatted and unformatted input operations on the stream. This class provides a standard object cin that is used to perform the input operations. The member functions of this class can be called through this object. Following are the details of member functions of this class:

| Function | Description and Declarations |
| :--- | :--- |
| gcount() | This function returns the number of unformatted characters last extracted from the input stream. It is used to count the number of characters in a given string including the null character. If a text contains five characters then it returns its size 6 because it also counts the last null character of the string. Following is the general declaration of this function:
int gcount(); |
| get() | This function is used to read a single character or block of characters from the input stream. Following are the general declarations of this function:
int get(void);
get(char *str);
get (char* Array_name, int Array_size );
The first declaration of get() function reads a single character from the input stream and returns its ASCII code to the integer variable. The second declaration of the get() function reads a single character and assign it to the argument *str. The third declaration of the get() function reads a single character or block of characters from the input stream and stores the read characters into the array Array_name. This declaration reads characters until the numbers of characters we entered are equal to the value of the second argument Array_size or if we enter a new line character. The characters reading process also stops if end of the file is reached in the input sequence or if an error occurs during the input operation. |