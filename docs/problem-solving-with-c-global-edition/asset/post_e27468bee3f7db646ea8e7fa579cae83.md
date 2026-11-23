
### DISPLAY 8.8 Palindrome Testing Program (part 3 of 3)

```cpp
for (int i = 0; i < s_length; i++)
{
    string a_char = s.substr(i,1); //A one-character string
    int location = punct.find(a_char, 0);
    //Find location of successive characters
    //of src in punct.
    if (location < 0 || location >= punct_length)
    no_punct = no_punct + a_char; //a_char not in punct, so keep it
    }
return no_punct;
}
//uses functions make_lower, remove_punct
bool isPal(const string& s)
{
    string punct(".;:?!\"-"); //includes a blank
    string str(s);
    str = make_lower(str);
    string lower_str = remove_punct(str, punct);
    return (lower_str == reverse(lower_str));
}
```

### Sample Dialogue

> Enter a candidate for palindrome test
> followed by pressing Return.
> Madam, I'm Adam.
> "Madam, I'm Adam." is a palindrome.

### Sample Dialogue

> Enter a candidate for palindrome test
> followed by pressing Return.
> Radar
> "Radar" is a palindrome.

### Sample Dialogue

> Enter a candidate for palindrome test
> followed by pressing Return.
> Am I a palindrome?
> "Am I a palindrome?" is not a palindrome.

The first three lines of remove_punct declare variables for use in the function. The for loop runs through the characters of the parameters one at a time and tries to find them in the punct string. To do this, a string that is the substring of s, of length 1 at each character position, is extracted. The position of this substring in the punct string is determined using the find member function. If this one-character string is not in the punct string, then the one-character string is concatenated to the no_punct string that is to be returned.

### = and == Are Different for strings and C Strings

The operators =, ==, !=, <, >, <=, >=, when used with the standard C++ type string, produce results that correspond to our intuitive notion of how strings compare. They do not misbehave as they do with the C strings, as we discussed in Section 8.1.

## SELF-TEST EXERCISES

- 17. Consider the following code:

  ```cpp
  string s1, s2("Hello");
  cout << "Enter a line of input:\n";
  cin >> s1;
  if (s1 == s2)
      cout << "Equal\n";
  else
      cout << "Not equal\n";
  ```

  If the dialogue begins as follows, what will be the next line of output?

  Enter a line of input: Hello friend!

- 18. What is the output produced by the following code?

  ```cpp
  string s1, s2("Hello");
  s1 = s2;
  s2[0] = 'J';
  cout << s1 << " " << s2;
  ```

### Converting Between string Objects and C Strings

You have already seen that C++ will perform an automatic type conversion to allow you to store a C string in a variable of type string. For example, the following will work fine:

```cpp
char a_c_string[] = "This is my C string.";
string string_variable;
string_variable = a_c_string;
```

However, the following will produce a compiler error message:

```cpp
a_c_string = string_variable; // ILLEGAL
```

The following is also illegal:

```cpp
strcpy(a_c_string, string_variable); // ILLEGAL
```

strcpy cannot take a string object as its second argument, and there is no automatic conversion of string objects to C strings, which is the problem we cannot seem to get away from.

To obtain the C string corresponding to a string object, you must perform an explicit conversion. This can be done with the string member function c_str( ). The correct version of the copying we have been trying to do is the following:

```cpp
strcpy(a_c_string, string_variable.c_str()); // Legal;
```

Note that you need to use the strcpy function to do the copying. The member function c_str( ) returns the C string corresponding to the string calling object. As we noted earlier in this chapter, the assignment operator does not work with C strings. So, just in case you thought the following might work, we should point out that it too is illegal.

```cpp
a_c_string = string_variable.c_str(); // ILLEGAL
```

### Converting Between Strings and Numbers

Prior to C++11 it was a bit complicated to convert between strings and numbers, but in C++11 it is simply a matter of calling a function. Use stof, stod, stoi, or stol to convert a string to a float, double, int, or long, respectively. Use to_string to convert a numeric type to a string. These functions are illustrated in the following example:

```cpp
int i;
double d;
string s;
i = stoi("35"); // Converts the string "35" to an integer 35
d = stod("2.5"); // Converts the string "2.5" to the double 2.5
s = to_string(d * d); // Converts the double 5.0 to a string "5.0000 "
cout << i << " " << d << " " << s << endl;
```

The output is 35 2.5 5.0000.

## 8.3 VECTORS

> "Well, I'll eat it," said Alice, "and if it makes me grow larger, I can reach the key; and if it makes me grow smaller, I can creep under the door; so either way I'll get into the garden..."
>
> LEWIS CARROLL, Alice's Adventures in Wonderland

Vectors can be thought of as arrays that can grow (and shrink) in length while your program is running. In C++, once your program creates an array, it cannot change the length of the array. Vectors serve the same purpose as arrays except that they can change length while the program is running. Vectors are part of a standard C++ library known as the STL (Standard Template Library), which we cover in more detail in Chapter 18.

You need not read the previous sections of this chapter before covering this section.

### Vector Basics

Like an array, a vector has a base type, and like an array, a vector stores a collection of values of its base type. However, the syntax for a vector type and a vector variable declaration are different from the syntax for arrays.

You declare a variable v for a vector with base type int as follows:

Declaring a vector variable

```cpp
vector<int> v;
```

The notation vector <Base_Type> is a template class, which means you can plug in any type for Base_Type and that will produce a class for vectors with that base type. You can think of this as specifying the base type for a vector in the same sense as you specify a base type for an array. You can use any type, including class types, as the base type for a vector. The notation vector <int> is a class name, and so the previous declaration of v as a vector of type vector <int> includes a call to the default constructor for the class vector <int>, which creates a vector object that is empty (has no elements).

Vector elements are indexed starting with 0, the same as arrays. The array square brackets notation can be used to read or change these elements, just as with an array. For example, the following changes the value of the ith element of the vector v and then outputs that changed value. (i is an int variable.)

```cpp
v[i] = 42;
cout << "The answer is " << v[i];
```

There is, however, a restriction on this use of the square brackets notation with vectors that is unlike the same notation used with arrays. You can use v[i] to change the value of the ith element. However, you cannot initialize the ith element using v[i]; you can only change an element that has already been given some value. To add an element to an index position of a vector for the first time, you would normally use the member function push_back.

You add elements to a vector in order of positions, first at position 0, then position 1, then 2, and so forth. The member function push_back adds an element in the next available position. For example, the following gives initial values to elements 0, 1, and 2 of the vector sample:

```cpp
vector<double> sample;
sample.push_back(0.0);
sample.push_back(1.1);
sample.push_back(2.2);
```

In C++11 we can initialize a vector the same way we initialize an array:

```cpp
vector <double> sample = {0.0, 1.1, 2.2};
```

The number of elements in a vector is called the size of the vector. The member function size can be used to determine how many elements are in a vector. For example, after the previously shown code is executed, sample.size() returns 3. You can write out all the elements currently in the vector sample as follows:

```cpp
for (int i = 0; i < sample.size(); i++)
    cout << sample[i] << endl;
```

The function size returns a value of type unsigned int, not a value of type int. (The type unsigned int allows only nonnegative integer values.) This returned value should be automatically converted to type int when it needs to be of type int, but some compilers may warn you that you are using an unsigned int where an int is required. If you want to be very safe, you can always apply a type cast to convert the returned unsigned int to an int or, in cases like this for loop, use a loop control variable of type unsigned int as follows:

```cpp
for (unsigned int i = 0; i < sample.size(); i++)
    cout << sample[i] << endl;
```

Equivalently, we could use the ranged for loop:

```cpp
for (auto i : sample)
    cout << i << endl;
```

A simple demonstration illustrating some basic vector techniques is given in Display 8.9.

There is a vector constructor that takes one integer argument and will initialize the number of positions given as the argument. For example, if you declare v as follows:

```cpp
vector<int> v(10);
```

then the first ten elements are initialized to 0, and v.size() would return 10. You can then set the value of the ith element using v[i] for values of i equal to 0 through 9. In particular, the following could immediately follow the declaration:

```cpp
for (unsigned int i = 0; i < 10; i++)
    v[i] = i;
```
