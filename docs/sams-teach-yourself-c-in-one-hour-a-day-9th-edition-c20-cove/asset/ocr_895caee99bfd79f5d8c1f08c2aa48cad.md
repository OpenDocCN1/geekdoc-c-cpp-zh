than 20 characters. The reason it does so is that the character buffer declared in Line 7 meant to store user input has a fixed—static—length of 21 characters. Because the last character in the string needs to be a null terminator (`'\0'`), the maximum length of text stored by the buffer is 20 characters. However, `cin` will not verify the length of the character array `userInput` being used and will therefore exceed its bounds if the user enters a word that is 21 characters or longer.

**Tip**

A bug wherein the bounds of an array are crossed is called a *buffer overflow*. In addition to compromising the stability of your application, a buffer overflow is considered a vulnerability that makes your C++ application insecure.

Note the use of `strlen()` in Line 10 to compute the length of the string. `strlen()` goes through the character array and counts the number of characters crossed until it reaches the null terminator that indicates the end of the string. This null terminator has been inserted by `cin` at the end of the user's input. This behavior of `strlen()` makes it dangerous as it can easily walk past the bounds of the character array if the user has supplied text longer than the mentioned limit. One way to solve this problem would be to implement a check ensuring that the limits of the character buffer aren't crossed. Listing 6.2 in Lesson 6 implements one such check.

**Caution**

Applications programmed in C (or in C++ by programmers who have a strong C background) often use string copy functions such as `strcpy()`, concatenation functions such as `strcat()`, and `strlen()` to determine the length of a string, in addition to other functions of this kind.

These functions take C-style strings as input and are dangerous as they seek the null terminator and can exceed the boundaries of the character array they're using if the programmer has not ensured the presence of the terminating null.

The preferred way, however, is to avoid using character arrays for string operations. Use the C++ standard library class `std::string` instead.

# C++ Strings: Using `std::string`

C++ standard strings are an efficient and safer way to deal with text input—and to perform string manipulations like concatenations. `std::string` is not static in size like a `char` array implementation of a C-style string is and can scale up when more data needs to be stored in it. Listing 4.7 shows the use of `std::string` to manipulate string data.