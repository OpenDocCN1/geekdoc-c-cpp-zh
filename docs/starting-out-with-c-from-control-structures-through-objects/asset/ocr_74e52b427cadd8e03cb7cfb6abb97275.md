```
cout << "Enter a value in feet: ";
cin >> f;
distance.setFeet(f);
cout << "Enter a value in inches: ";
cin >> i;
distance.setInches(i);
```

By overloading the stream insertion operator (<<), you could send the distance object to cout, as shown in the following code, and have the screen output automatically formatted in the correct way.

```
cout << distance;
```

Likewise, by overloading the stream extraction operator (>>), the distance object could take values directly from cin, as shown here.

```
cin >> distance;
```

Overloading these operators is done in a slightly different way, however, than overloading other operators. These operators are actually part of the ostream and istream classes defined in the C++ runtime library. (The cout and cin objects are instances of ostream and istream.) You must write operator functions to overload the ostream version of << and the istream version of >>, so they work directly with a class such as FeetInches. The FeetInches class in the Student Source Code Folder Chapter 14\\FeetInches Version 4 contains functions to overload the << and >> operators. Here is the function that overloads the << operator:

```
ostream &operator << (ostream &strm, const FeetInches &obj)
{
   strm << obj.feet << " feet, " << obj.inches << " inches";
   return strm;
}
```

Notice the function has two parameters: an ostream reference object and a const FeetInches reference object. The ostream parameter will be a reference to the actual ostream object on the left side of the << operator. The second parameter is a reference to a FeetInches object. This parameter will reference the object on the right side of the << operator. This function tells C++ how to handle any expression that has the following form:

```
ostreamObject << FeetInchesObject
```

So, when C++ encounters the following statement, it will call the overloaded operator<< function:

```
cout << distance;
```

Notice that the function's return type is ostream &. This means that the function returns a reference to an ostream object. When the return strm statement executes, it doesn't return a copy of strm, but a reference to it. This allows you to chain together several expressions using the overloaded << operator, such as:

```
cout << distancel << " " << distance2 << endl;
```

Here is the function that overloads the stream extraction operator to work with the FeetInches class: