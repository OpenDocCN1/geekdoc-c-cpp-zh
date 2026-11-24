

```cpp
while (first < last) { // we haven't reached the middle
    if (s[first] != s[last]) return false;
    ++first; // move forward
    --last; // move backward
}
return true;
}
```

To exercise `is_palindrome()`, we first have to get characters read into the array. One way to do that safely (i.e., without risk of overflowing the array) is like this:

```cpp
istream& read_word(istream& is, char* buffer, int max)
// read at most max-1 characters from is into buffer
{
    is.width(max); // read at most max-1 characters in the next >>
    is >> buffer; // read whitespace-terminated word,
    return is; // add zero after the last character read into buffer
}
```

Setting the istream's width appropriately prevents buffer overflow for the next `>>` operation. Unfortunately, it also means that we don't know if the read terminated by whitespace or by the buffer being full (so that we need to read more characters). Also, who remembers the details of the behavior of `width()` for input? The standard library `string` and `vector` are really better as input buffers because they expand to fit the amount of input. The terminating 0 character is needed because most popular operations on arrays of characters (C-style strings) assume 0 termination. Using `read_word()` we can write

```cpp
int main()
{
    const int max = 128;
    char s[max];
    while (read_word(cin, s, max)) {
        cout << s << " is";
        if (!is_palindrome(s, strlen(s))) cout << " not";
        cout << " a palindrome\n";
    }
}
```

The `strlen(s)` call returns the number of characters in the array after the call of `read_word()`, and `cout << s` outputs the characters in the array up to the terminating 0.

We consider this "array solution" significantly messier than the "string solution," and it gets much worse if we try to seriously deal with the possibility of long strings. See exercise 10.

## 18.6.3 Palindromes using pointers

Instead of using indices to identify characters, we could use pointers:

```cpp
bool is_palindrome(const char* first, const char* last)
// first points to the first letter, last to the last letter
{
    while (first < last) { // we haven't reached the middle
        if (*first != *last) return false;
        ++first; // move forward
        --last; // move backward
    }
    return true;
}
```

Note that we can actually increment and decrement pointers. Increment makes a pointer point to the next element of an array and decrement makes a pointer point to the previous element. If the array doesn't have such a next element or previous element, you have a serious uncaught out-of-range error. That's another problem with pointers.

We call this `is_palindrome()` like this:

```cpp
int main()
{
    const int max = 128;
    char s[max];
    while (read_word(cin, s, max)) {
        cout << s << " is";
        if (!is_palindrome(&s[0], &s[strlen(s) - 1])) cout << " not";
        cout << " a palindrome\n";
    }
}
```

Just for fun, we rewrite `is_palindrome()` like this:

```cpp
bool is_palindrome(const char* first, const char* last)
// first points to the first letter, last to the last letter
{
    if (first < last) {
        if (*first != *last) return false;
        return is_palindrome(++first, --last);
    }
    return true;
}
```

This code becomes obvious when we rephrase the definition of palindrome: a word is a palindrome if the first and the last characters are the same and if the substring you get by removing the first and the last characters is a palindrome.

## Drill

In this chapter, we have two drills: one to exercise arrays and one to exercise vectors in roughly the same manner. Do both and compare the effort involved in each.

## Array drill:

- 1. Define a global int array `ga` of ten ints initialized to 1, 2, 4, 8, 16, etc.
- 2. Define a function `f()` taking an int array argument and an int argument indicating the number of elements in the array.
- 3. In `f()`:
  - a. Define a local int array `la` of ten ints.
  - b. Copy the values from `ga` into `la`.
  - c. Print out the elements of `la`.
  - d. Define a pointer `p` to int and initialize it with an array allocated on the free store with the same number of elements as the argument array.
  - e. Copy the values from the argument array into the free-store array.
  - f. Print out the elements of the free-store array.
  - g. Deallocate the free-store array.
- 4. In `main()`:
  - a. Call `f()` with `ga` as its argument.
  - b. Define an array `aa` with ten elements, and initialize it with the first ten factorial values (1, 2!, 3!, 4!, etc.).
  - c. Call `f()` with `aa` as its argument.

## Standard library vector drill:

- 1. Define a global `vector<int> gv`; initialize it with ten ints, 1, 2, 4, 8, 16, etc.
- 2. Define a function `f()` taking a `vector<int>` argument.
- 3. In `f()`:
  - a. Define a local `vector<int> lv` with the same number of elements as the argument vector.
  - b. Copy the values from `gv` into `lv`.
  - c. Print out the elements of `lv`.
  - d. Define a local `vector<int> lv2`; initialize it to be a copy of the argument array.
  - e. Print out the elements of `lv2`.
- 4. In `main()`:
  - a. Call `f()` with `gv` as its argument.
  - b. Define a `vector<int> vv`, and initialize it with the first ten factorial values (1, 2!, 3*2*1, 4*3*2*1, etc.).
  - c. Call `f()` with `vv` as its argument.

## Review

- 1. What does "Caveat emptor!" mean?
- 2. What is the default meaning of copying for class objects?
- 3. When is the default meaning of copying of class objects appropriate? When is it inappropriate?
- 4. What is a copy constructor?
- 5. What is a copy assignment?
- 6. What is the difference between copy assignment and copy initialization?
- 7. What is shallow copy? What is deep copy?
- 8. How does the copy of a `vector` compare to its source?
- 9. What are the five "essential operations" for a class?
- 10. What is an `explicit` constructor? Where would you prefer one over the (default) alternative?
- 11. What operations may be invoked implicitly for a class object?
- 12. What is an array?
- 13. How do you copy an array?
- 14. How do you initialize an array?
- 15. When should you prefer a pointer argument over a reference argument? Why?
- 16. What is a C-style string?
- 17. What is a palindrome?

## Terms

- array
- array initialization
- copy assignment
- copy constructor
- deep copy
- default constructor
- essential operations
- explicit constructor
- palindrome
- shallow copy

## Exercises

- 1. Write a function, `char* strdup(const char*)`, that copies a C-style string into memory it allocates on the free store. Do not use any standard library functions. Do not use subscripting; use the dereference operator `*` instead.
- 2. Write a function, `char* findx(const char* s, const char* x)`, that finds the first occurrence of the C-style string `x` in `s`. Do not use any standard library functions. Do not use subscripting; use the dereference operator `*` instead.
- 3. Write a function, `int strcmp(const char* s1, const char* s2)`, that compares C-style strings. Let it return a negative number if `s1` is lexicographically before `s2`, zero if `s1` equals `s2`, and a positive number if `s1` is lexicographically after `s2`. Do not use any standard library functions. Do not use subscripting; use the dereference operator `*` instead.
- 4. Consider what happens if you give `strdup()`, `findx()`, and `strcmp()` an argument that is not a C-style string. Try it! First figure out how to get a `char*` that doesn't point to a zero-terminated array of characters and then use it (never do this in real – non-experimental – code; it can create havoc). Try with free-store-allocated and stack-allocated "fake C-style strings." If the results still look reasonable, turn off debug mode. Redesign and re-implement those three functions so that they take another argument giving the maximum number of elements allowed in argument strings. Then, test that with correct C-style strings and "bad" strings.
- 5. Write a function, `string cat_dot(const string& s1, const string& s2)`, that concatenates two strings with a dot in between. For example, `cat_dot("Niels", "Bohr")` will return a string containing `Niels.Bohr`.
- 6. Modify `cat_dot()` from the previous exercise to take a string to be used as the separator (rather than dot) as its third argument.
- 7. Write versions of the `cat_dot()`s from the previous exercises to take C-style strings as arguments and return a free-store-allocated C-style string as the result. Do not use standard library functions or types in the implementation. Test these functions with several strings. Be sure to free (using `delete`) all the memory you allocated from free store (using `new`). Compare the effort involved in this exercise with the effort involved for exercises 5 and 6.
- 8. Rewrite all the functions in §18.6 to use the approach of making a backward copy of the string and then comparing; for example, take "home", generate 
- 9. Consider the memory layout in §17.3. Write a program that tells the order in which static storage, the stack, and the free store are laid out in memory. In which direction does the stack grow: upward toward higher addresses or downward toward lower addresses? In an array on free store, are elements with higher indices allocated at higher or lower addresses?

