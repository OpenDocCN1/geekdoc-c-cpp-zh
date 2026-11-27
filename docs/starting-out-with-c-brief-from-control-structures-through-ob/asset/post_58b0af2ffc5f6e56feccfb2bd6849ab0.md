
Let's look at the parts of this function call format.

- `fileObject` is the name of a file stream object.
- `address` is the starting address of the section of memory that is to be written to the file. This argument is expected to be the address of a `char` (or a pointer to a `char`).
- `size` is the number of bytes of memory to write. This argument must be an integer value.

For example, the following code uses a file stream object named `file` to write a character to a binary file.

```
char letter = 'A';
file.write(&letter, sizeof(letter));
```

The first argument passed to the `write` function is the address of the `letter` variable. This tells the write function where the data that is to be written to the file is located. The second argument is the `size` of the `letter` variable, which is returned from the `sizeof` operator. This tells the write function the number of bytes of data to write to the file. Because the sizes of data types can vary among systems, it is best to use the `sizeof` operator to determine the number of bytes to write. After this function call executes, the contents of the `letter` variable will be written to the binary file associated with the `file` object.

The following code shows another example. This code writes an entire `char` array to a binary file.

```
char data[] = {'A', 'B', 'C', 'D'};
file.write(data, sizeof(data));
```

In this code, the first argument is the name of the data array. By passing the name of the array we are passing a pointer to the beginning of the array. Because `data` is an array of `char` values, the name of the array is a pointer to a `char`. The second argument passes the name of the array to the `sizeof` operator. When the name of an array is passed to the `sizeof` operator, the operator returns the number of bytes allocated to the array. After this function call executes, the contents of the `data` array will be written to the binary file associated with the `file` object.

The `read` member function is used to read binary data from a file into memory. The general format of the `read` member function is

```
fileobject.read(address, size);
```

Here are the parts of this function call format:

- `fileObject` is the name of a file stream object.
- `address` is the starting address of the section of memory where the data being read from the file is to be stored. This is expected to be the address of a `char` (or a pointer to a `char`).
- `size` is the number of bytes of memory to read from the file. This argument must be an integer value.

For example, suppose we want to read a single character from a binary file and store that character in the `letter` variable. The following code uses a file stream object named `file` to do just that.

```
char letter;
file.read(&letter, sizeof(letter));
```

The first argument passed to the read function is the address of the letter variable. This tells the read function where to store the value that is read from the file. The second argument is the size of the letter variable. This tells the read function the number of bytes to read from the file. After this function executes, the letter variable will contain a character that was read from the file.

The following code shows another example. This code reads enough data from a binary file to fill an entire char array.

```
char data[4];
file.read(data, sizeof(data));
```

In this code, the first argument is the address of the data array. The second argument is the number of bytes allocated to the address. On a system that uses 1-byte characters, this function will read four bytes from the file and store them in the data array.

## Program 12-13

```
// This program uses the write and read functions.
#include <iostream>
#include <fstream>
using namespace std;
int main()
{
   const int SIZE = 4;
   char data[SIZE] = {'A', 'B', 'C', 'D'};
   fstream file;
   // Open the file for output in binary mode.
   file.open("test.dat", ios::out | ios::binary);
   // Write the contents of the array to the file.
   cout << "Writing the characters to the file.\n";
   file.write(data, sizeof(data));
   // Close the file.
   file.close();
   // Open the file for input in binary mode.
   file.open("test.dat", ios::in | ios::binary);
   // Read the contents of the file into the array.
   cout << "Now reading the data back into memory.\n";
   file.read(data, sizeof(data));
   // Display the contents of the array.
   for (int count = 0; count < SIZE; count++)
      cout << data[count] << " ";
   cout << endl;
   // Close the file.
   file.close();
   return 0;
}
```

## Program Output

Writing the characters to the file.
Now reading the data back into memory.
A B C D

### Writing Data Other Than char to Binary Files

Because the write and read member functions expect their first argument to be a pointer to a char, you must use a type cast when writing and reading items that are of other data types. To convert a pointer from one type to another you should use the reinterpret_cast type cast. The general format of the type cast is

```
reinterpret_cast<dataType>(value)
```

where dataType is the data type that you are converting to, and value is the value that you are converting. For example, the following code uses the type cast to store the address of an int in a char pointer variable.

```
int x = 65;
char *ptr;
ptr = reinterpret_cast<char *>(&x);
```

The following code shows how to use the type cast to pass the address of an integer as the first argument to the write member function.

```
int x = 27;
file.write(reinterpret_cast<char *>(&x), sizeof(x));
```

After the function executes, the contents of the variable x will be written to the binary file associated with the file object. The following code shows an int array being written to a binary file.

```
const int SIZE = 10;
int numbers[SIZE] = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
file.write(reinterpret_cast<char *>(numbers), sizeof(numbers));
```

After this function call executes, the contents of the numbers array will be written to the binary file. The following code shows values being read from the file and stored into the numbers array.

```
const int SIZE = 10;
int numbers[SIZE];
file.read(reinterpret_cast<char *>(numbers), sizeof(numbers));
```

## Program 12-14

```
// This program uses the write and read functions.
#include <iostream>
#include <fstream>
#include <cstdlib>
using namespace std;

int main()
{
   const int SIZE = 10;
   fstream file;
   int numbers[SIZE] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

   // Open the file for output in binary mode.
   file.open("numbers.dat", ios::out | ios::binary);

   // Write the contents of the array to the file.
   cout << "Writing the data to the file.\n";
   file.write(reinterpret_cast<char *>(numbers), sizeof(numbers));

   // Close the file.
   file.close();

   // Open the file for input in binary mode.
   file.open("numbers.dat", ios::in | ios::binary);

   // Read the contents of the file into the array.
   cout << "Now reading the data back into memory.\n";
   file.read(reinterpret_cast<char *>(numbers), sizeof(numbers));

   // Display the contents of the array.
   for (int count = 0; count < SIZE; count++)
      cout << numbers[count] << " ";
   cout << endl;

   // Close the file.
   file.close();
   return 0;
}
```

## Program Output

Writing the data to the file.
Now reading the data back into memory.
1 2 3 4 5 6 7 8 9 10

## 12.8 Creating Records with Structures

CONCEPT: Structures may be used to store fixed-length records to a file.

Earlier in this chapter the concept of fields and records was introduced. A field is an individual piece of data pertaining to a single item. A record is made up of fields and is a complete set of data about a single item. For example, a set of fields might be a person's name, age, address, and phone number. Together, all those fields that pertain to one person make up a record.

In C++, structures provide a convenient way to organize data into fields and records. For example, the following code could be used to create a record containing data about a person.

```
const int NAME_SIZE = 51, ADDR_SIZE = 51, PHONE_SIZE = 14;
struct Info
{
   char name[NAME_SIZE];
   int age;
   char address1[ADDR_SIZE];
   char address2[ADDR_SIZE];
   char phone[PHONE_SIZE];
};
```

Besides providing an organizational structure for data, structures also package data into a single unit. For example, assume the structure variable person is defined as

```
Info person;
```

Once the members (or fields) of person are filled with data, the entire variable may be written to a file using the write function:

```
file.write(reinterpret_cast<char *>(&person), sizeof(person));
```

The first argument is the address of the person variable. The reinterpret_cast operator is used to convert the address to a char pointer. The second argument is the sizeof operator with person as its argument. This returns the number of bytes used by the person structure. Program 12-15 demonstrates this technique.

NOTE: Because structures can contain a mixture of data types, you should always use the ios::binary mode when opening a file to store them.

## Program 12-15

```
// This program uses a structure variable to store a record to a file.
#include <iostream>
#include <fstream>
using namespace std;
