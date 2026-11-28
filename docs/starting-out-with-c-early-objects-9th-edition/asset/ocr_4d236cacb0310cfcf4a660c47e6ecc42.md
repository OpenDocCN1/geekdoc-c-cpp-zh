2. To allow expressions (such as b + c) in the second parameter, the second parameter should be passed by value. The first parameter should be passed by reference because ostream parameters should never be passed by value.

In addition, the stream insertion operator should return its stream parameter so that several output expressions can be chained together, as in

```
Length b(4, 8), c(2, 5);
cout << b << " " << b + c;
```

Putting all of this together, we see that the stream insertion operator should be written as

```
ostream &operator<<(ostream& out, Length a)
{
 out << a.getFeet() << " feet, " << a.getInches() << " inches";
 return out;
}
```

Overloading the stream output operator is useful because it allows for the various fields of a complex class to be labeled during output.

Overloading the stream input operator is similar, except that the class parameter signifying the object to be read into must be passed by reference. Thus, the header for the stream input operator looks like this:

```
istream &operator>>(istream &in, Length &a);
```

The full implementation of this function can be found in lines 3–18 of the following listing of Length1.cpp. At first glance, the function appears to be useful in that it relieves the programmer of the necessity of issuing prompts for the different parts of the object when the user is entering data at the screen and keyboard. Notice, however, that the prompts become an irritating distraction if the operator is being used to read Length objects from a non-keyboard source such as a file or network connection.

# Contents of Length1.h

```
1 #ifndef _LENGTH1_H
2 #define _LENGTH1_H
3 #include <iostream>
4 using namespace std;
5
6 class Length
7 {
8 private:
9 int len_inches;
10
11 public:
12 Length(int feet, int inches)
13 {
14 setLength(feet, inches);
15 }
16 Length(int inches){ len_inches = inches; }
17 int getFeet() const { return len_inches / 12; }
18 int getInches() const { return len_inches % 12; }
19 void setLength(int feet, int inches)
```