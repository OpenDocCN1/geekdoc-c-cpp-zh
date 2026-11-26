```
25:
26: int main()
27: {
28:   Human firstMan("Adam", 25);
29:   Human firstWoman("Eve", 28);
30:
31:   firstMan.IntroduceSelf();
32:   firstWoman.IntroduceSelf();
33:   return 0;
34: }
```

# Output

Overloaded constructor creates Adam of age 25
Overloaded constructor creates Eve of age 28
I am Adam and am 25 years old
I am Eve and am 28 years old

# Analysis

This version of the class Human has only one constructor that takes a string and an int as input parameters (see Line 11). There is no default constructor available, and given the presence of an overloaded constructor, the C++ compiler does not generate a default constructor for you. You therefore cannot create an object of the class Human like this:

```
Human firstMan; // error - no default constructor available
```

This example also demonstrates the ability to create an object of the class Human with name and age set at instantiation, and no possibility to change them later. This is because the name attribute of Human is stored as a private variable. Human::name cannot be accessed or modified by main(), or by any entity that is not a member of the class Human. In other words, the user of the class Human is forced by the overloaded constructor to specify a name (and age) for every object she creates and is not allowed to change that name thereafter. This models a real-world scenario quite well, don't you think? You were named at birth; people are allowed to know your name, but nobody (except you) has the authority to change it.

# Constructor Parameters with Default Values

Just as functions can have parameters with default values specified, so can constructors. What you see in the following code is a slightly modified version of the constructor from Listing 9.5 at Line 11, where the age parameter has a default value of 25:

```
class Human
{
private:
  string name;
  int age;
```