
This statement increments the address contained in `pdata` by the number of bytes occupied by one element of the array `data`. In general, the expression `pdata+n`, where `n` can be any expression resulting in an integer, adds `n*sizeof(double)` to the address contained in the pointer `pdata`, because it was declared to be of type pointer to `double`. This is illustrated in Figure 4-8.

```
double data[5];
```

![](img/285328c3dc38864544b261ce1963585c_236_0.png)

## FIGURE 4-8

In other words, incrementing or decrementing a pointer works in terms of the type of the object pointed to. Increasing a pointer to `long` by one changes its contents to the next `long` address, and so increments the address by four. Similarly, incrementing a pointer to `short` by one increments the address by two. The more common notation for incrementing a pointer is using the increment operator, for example:

```
pdata++; // Increment pdata to the next element
```

This is equivalent to (and more common than) the `+=` form. However, I used the preceding `+=` form to make it clear that although the increment value is actually specified as one, the effect is usually an address increment greater than one, except in the case of a pointer to type `char`.

> NOTE The address resulting from an arithmetic operation on a pointer can be a value ranging from the address of the first element of the array to the address that is one beyond the last element. Accessing an address that does not refer to an element within the array results in undefined behavior.

You can, of course, dereference a pointer on which you have performed arithmetic (there wouldn't be much point to it otherwise). For example, assuming that `pdata` is still pointing to `data[2]`, this statement,

```
* (pdata + 1) = * (pdata + 2) ;
```

is equivalent to:

```
data[3] = data[4];
```

When you want to dereference a pointer after incrementing the address it contains, the parentheses are necessary because the precedence of the indirection operator is higher than that of the arithmetic operators, + and -. If you write the expression *pdata+1, instead of *(pdata+1), this adds one to the value stored at the address contained in pdata, which is equivalent to executing data[2]+1. Because this isn't an lvalue, its use in the previous assignment statement causes the compiler to generate an error message.

You can use an array name as though it were a pointer for addressing elements of an array. If you have the same one-dimensional array as before, declared as

```
long data[5];
```

using pointer notation, you can refer to the element data[3], for example, as *(data+3). This kind of notation can be applied generally so that, corresponding to the elements data[0], data[1], data[2], you can write *data, *(data+1), *(data+2), and so on.

## TRY IT OUT Array Names as Pointers

You could practice this aspect of array addressing with a program to calculate prime numbers (a prime number is divisible only by itself and one).

![](img/285328c3dc38864544b261ce1963585c_237_0.png)

```
// Ex4_09.cpp
// Calculating primes
#include <iostream>
#include <cmath>
using std::cout;
using std::endl;
using std::setw;

int main()
{
   const int MAX(100);       // Number of primes required
   long primes[MAX] = { 2,3,5 }; // First three primes defined
   long trial(5);            // Candidate prime
   int count(3);             // Count of primes found
   bool found(false);        // Indicates when a prime is found

   do
   {
      trial += 2;            // Next value for checking
      found = false;         // Set found indicator

      for(int i = 0; i < count; i++) // Try division by existing primes
      {
         found = (trial % *(primes + i)) == 0; // True for exact division
         if(found)          // If division is exact
            break;          // it's not a prime
      }

   if (!found)
      *(primes + count++) = trial; // We got one...
   }while(count < MAX); // ...so save it in primes array

   // Output primes 5 to a line
   for(int i = 0; i < MAX; i++)
   {
      if(i % 5 == 0) // New line on 1st, and every 5th line
         cout << endl;
      cout << setw(10) << *(primes + i);
   }
   cout << endl;
   return 0;
}
```

code snippet Ex4_09.cpp

If you compile and execute this example, you should get the following output:

| 2 | 3 | 5 | 7 | 11 |
|---|---|---|---|---|
| 13 | 17 | 19 | 23 | 29 |
| 31 | 37 | 41 | 43 | 47 |
| 53 | 59 | 61 | 67 | 71 |
| 73 | 79 | 83 | 89 | 97 |
| 101 | 103 | 107 | 109 | 113 |
| 127 | 131 | 137 | 139 | 149 |
| 151 | 157 | 163 | 167 | 173 |
| 179 | 181 | 191 | 193 | 197 |
| 199 | 211 | 223 | 227 | 229 |
| 233 | 239 | 241 | 251 | 257 |
| 263 | 269 | 271 | 277 | 281 |
| 283 | 293 | 307 | 311 | 313 |
| 317 | 331 | 337 | 347 | 349 |
| 353 | 359 | 367 | 373 | 379 |
| 383 | 389 | 397 | 401 | 409 |
| 419 | 421 | 431 | 433 | 439 |
| 443 | 449 | 457 | 461 | 463 |
| 467 | 479 | 487 | 491 | 499 |
| 503 | 509 | 521 | 523 | 541 |

## How It Works

You have the usual #include statements for the iostream header file for input and output, and for iomanip, because you will use a stream manipulator to set the field width for output.

You use the constant MAX to define the number of primes that you want the program to produce. The primes array, which stores the results, has the first three primes already defined to start the process off. All the work is done in two loops: the outer do-while loop, which picks the next value to be checked and adds the value to the primes array if it is prime, and the inner for loop that actually checks the value to see whether it's prime or not.

The algorithm in the for loop is very simple and is based on the fact that if a number is not a prime, it must be divisible by one of the primes found so far – all of which are less than the number in question because all numbers are either prime or a product of primes. In fact, only division by primes less than or equal to the square root of the number in question need to be checked, so this example isn’t as efficient as it might be.

```
found = (trial % *(primes + i)) == 0; // True for exact division
```

This statement sets the variable found to true if there’s no remainder from dividing the value in trial by the current prime *(primes+i) (remember that this is equivalent to primes[i]), and to 0 otherwise. The if statement causes the for loop to be terminated if found has the value true because the candidate in trial can’t be prime in that case.

After the for loop ends (for whatever reason), it’s necessary to decide whether or not the value in trial was prime. This is indicated by the value in the indicator variable found.

```
*(primes + count++) = trial; // ...so save it in primes array
```

If trial does contain a prime, this statement stores the value in primes[count] and then increments count through the postfix increment operator.

After MAX number of primes have been found, they are output with a field width of 10 characters, 5 to a line, as a result of this statement:

```
if(i % 5 == 0)
    cout << endl;
```

This starts a new line when i has the values 0, 5, 10, and so on.

## TRY IT OUT Counting Characters Revisited

To see how handling strings works in pointer notation, you could produce a version of the program you looked at earlier for counting the characters in a string:

```
// Ex4_10.cpp
// Counting string characters using a pointer
#include <iostream>
using std::cout;
using std::cin;
using std::endl;
int main()
{
   const int MAX(80); // Maximum array dimension
   char buffer[MAX]; // Input buffer
   char* pbuffer(buffer); // Pointer to array buffer

   cout << endl // Prompt for input
      << "Enter a string of less than "
      << MAX << " characters:"
      << endl;
   cin.getline(buffer, MAX, '\n'); // Read a string until \n
   while(*pbuffer) // Continue until \0
      pbuffer++;
   cout << endl
      << "The string \"" << buffer
      << ".\" has " << pbuffer - buffer << " characters.";
   cout << endl;
   return 0;
}
```

code snippet Ex4-10.cpp

Here's an example of typical output from this example:

```
Enter a string of less than 80 characters:
The tigers of wrath are wiser than the horses of instruction.
The string "The tigers of wrath are wiser than the horses of instruction." has 61 characters.
```

## How It Works

Here the program operates using the pointer pbuffer rather than the array name buffer. You don't need the count variable because the pointer is incremented in the while loop until '\0' is found. When the '\0' character is found, pbuffer will contain the address of that position in the string. The count of the number of characters in the string entered is therefore the difference between the address stored in the pointer pbuffer, and the address of the beginning of the array denoted by buffer.

You could also have incremented the pointer in the loop by writing the loop like this:

```
while(*pbuffer++); // Continue until \0
```

Now the loop contains no statements, only the test condition. This would work adequately, except for the fact that the pointer would be incremented after '\0' was encountered, so the address would be one more than the last position in the string. You would therefore need to express the count of the number of characters in the string as pbuffer-buffer-1.

Note that you can't use the array name here in the same way that you have used the pointer. The expression buffer++ is strictly illegal because you can't modify the address value that an array name represents. Even though you can use an array name in an expression as though it is a pointer, it isn't a pointer, because the address value that it represents is fixed.
