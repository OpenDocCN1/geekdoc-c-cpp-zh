# # C++, C#, and Python

It's quite likely that you will soon want to move on to programming in another language. The principles that you have learned with Java should see you well placed to go on to program in other languages – the obvious candidates are two other object-oriented programming languages, C++ and C#.

This section also points you in the right direction to find out more about programming languages in general. In particular, Python is an interesting new language that is well worth a look.

# ## C++

We've mentioned C++ a few times in this book, and we've also considered some of the differences between Java and C++. The main difference is that Java is seen by many to be more “pure” while C++ is more like a non-object-oriented language (C) with object-oriented features added.

With experience in Java, you should be able to recognise what simple C++ programs are doing. Much of the syntax is very similar; the designers of Java had obviously seen C++, and it made sense to keep some of the syntax identical. Here’s the traditional first program in Java:

```
```cpp
// hello.cc
//
// The traditional first C++ Program.
// // AMJ 15/9/2003
//#include <iostream>
using namespace std;
int main()
{
    cout << "hello, world" << endl;
    return 0;
}
```
```

You can see that a C++ program does not have to use a class. But then some of the keywords used in Java are the same as those in C++, and you can probably take an educated guess at what’s going on here.

The traditional second program written in C++ starts to show where the two languages are different, but there should still be plenty here that you can recognise or at least guess at the purpose of.

```
```cpp
// hello.cc
//
// The traditional first C++ Program.
// // AMJ 15/9/2003
//#include <iostream>
#include <string>
using namespace std;
int main()
{
    string name;
    cout << "Enter your name: ";
```
```