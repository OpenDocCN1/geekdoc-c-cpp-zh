# Instantiating the STL string Class and Making Copies

The `string` class features many overloaded constructors and therefore can be instantiated and initialized in many different ways. For example, you can simply initialize or assign a constant character string literal to a regular `STL std::string` object:

```
const char* constCStyleString = "Hello String";
std::string strFromConst(constCStyleString);
```

or

```
std::string strFromConst = constCStyleString;
```

The preceding is similar to

```
std::string str2("Hello String!");
```

As is apparent, instantiating a string object and initializing it to a value do not require supplying the length of the string or the memory allocation details; the constructor of the STL string class automatically provides this information.

Similarly, it is possible to use one `string` object to initialize another:

```
std::string str2Copy(str2);
```

You can also instruct the constructor of `string` to accept only the first `n` characters of the supplied input string:

```
// Initialize a string to the first 5 characters of another
std::string strPartialCopy(constCStyleString, 5);
```

You can also initialize a string to contain a specific number of instances of a particular character.

```
// Initialize a string object to contain 10 'a's
std::string strRepeatChars (10, 'a');
```

Listing 16.1 illustrates some popularly used `std::string` instantiation and string copy techniques.

# Input

# Listing 16.1 STL String Instantiation and Copy Techniques

```
0: #include <string>
1: #include <iostream>
2:
3: int main ()
4: {
5: using namespace std;
```