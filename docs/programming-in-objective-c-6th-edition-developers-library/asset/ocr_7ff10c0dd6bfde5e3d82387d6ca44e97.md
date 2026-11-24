# Initializing Array Elements

Just as you can assign initial values to variables when they are declared, you can assign initial values to the elements of an array. This is done by simply listing the initial values of the array, starting from the first element. Values in the list are separated by commas, and the entire list is enclosed in a pair of braces.

The statement

Click here to view code image

```
```
int integers[5] = { 0, 1, 2, 3, 4 };
```
```

sets the value of integers[0] to 0, integers[1] to 1, integers[2] to 2, and so on.

Arrays of characters are initialized in a similar manner; thus, the statement

Click here to view code image

```
```
char letters[5] = { 'a', 'b', 'c', 'd', 'e' };
```
```

defines the character array letters and initializes the five elements to the characters 'a', 'b', 'c', 'd', and 'e', respectively.

You don't have to completely initialize an entire array. If fewer initial values are specified, only an equal number of elements are initialized; the remaining values in the array are set to zero. Thus, the declaration

Click here to view code image

```
```
float sample_data[500] = { 100.0, 300.0, 500.5 };
```
```

initializes the first three values of sample_data to 100.0, 300.0, and 500.5 and sets the remaining 497 elements to 0.

By enclosing an element number in a pair of brackets, you can initialize specific array elements in any order. For example,

Click here to view code image

```
```
int x = 1233;
int a[] = { [9] = x + 1, [2] = 3, [1] = 2, [0] = 1 };
```
```

defines a 10-element array called a (based on the highest index in the array) and initializes the last element to the value of x + 1 (1234). In addition, it initializes the first three elements to 1, 2, and 3, respectively.

# Character Arrays

Program 13.2 illustrates how you can use a character array. However, one point is worthy of discussion. Can you spot it?

Program 13.2

Click here to view code image

```
```
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
```
```