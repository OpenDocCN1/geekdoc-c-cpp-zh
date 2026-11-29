
int x = 5;
int y = 12;
auto pos = find_if (coll.cbegin(), coll.end(), // range
          [=](int i) { // search criterion
            return i > x && i < y;
          });

cout << "first elem >5 and <12: " << *pos << endl;
}
```

When calling find_if(), you pass the corresponding predicate inline as the third argument:

```
auto pos = find_if (coll.cbegin(), coll.end(),
          [=] (int i) {
            return i > x && i < y;
          });
```

The lambda is just a function object taking an integer i and returning whether it is greater than x and less than y:

```
[=] (int i) {
  return i > x && i < y;
}
```

By specifying = as a capture inside [=], you pass the symbols, which are valid where the lambda gets declared, by value into the body of the lambda. Thus, inside the lambda, you have read access to the variables x and y declared in main(). With [&], you could even pass the values by reference so that inside the lambda, you could modify their values (see Section 3.11.0, page 29, for more details about captures).

Now compare this way to search for “the first element >5 and <12” with the other approaches provided by C++ before lambdas were introduced:

- In contrast to using handwritten loops:
// find first element > x and < y
vector<int>::iterator pos;
for (pos = coll.begin(); pos != coll.end(); ++pos) {
  if (*pos > x && *pos < y) {
    break; // the loop
  }
}

you benefit from using predefined algorithms and avoid a more or less ugly break.

- In contrast to using a self-written function predicate:
bool pred (int i)
{
  return i > x && i < y;
}
...

pos = find_if (coll.begin(), coll.end(), // range
                   pred);                  // search criterion

you don't have the problem that the details of the behavior are written somewhere else and you have to scroll up to find out what `find_if()` exactly is looking for, unless you have and trust a corresponding comment. In addition, C++ compilers optimize lambdas better than they do ordinary functions.

What's more, access to x and y becomes really ugly in this scenario. The usual solution before C++11 to use a function object (see Section 6.10, page 233) demonstrates the whole ugliness of this approach:

```
class Pred
{
private:
    int x;
    int y;
public:
    Pred (int xx, int yy) : x(xx), y(yy) {
    }
    bool operator() (int i) const {
        return i > x && i < y;
    }
};
...
pos = find_if (coll.begin(), coll.end(), // range
               Pred(x,y));               // search criterion
```

- In contrast to using binders (introduced in Section 6.10.3, page 241):
```cpp
pos = find_if (coll.begin(), coll.end(), // range
               bind(logical_and<bool>(),
                    bind(greater<int>(),_1,x),
                    bind(less<int>(),_1,y)));
```

you don't have problems understanding the expression defined here.

To summarize, lambdas provide the first convenient, readable, fast, and maintainable approach to use STL algorithms.

## Using Lambdas as Sorting Criterion

As another example, let's use a lambda expression to define the criterion when sorting a vector of Persons (see Section 6.8.2, page 228, for a corresponding program that uses a function to define the sorting criterion):

```
// stl/sort2.cpp
#include <algorithm>
#include <deque>
#include <string>
#include <iostream>
using namespace std;

class Person {
public:
    string firstname() const;
    string lastname() const;
};
...

int main()
{
    deque<Person> coll;
    ...

    // sort Persons according to lastname (and firstname):
    sort(coll.begin(),coll.end(),    // range
         [](const Person& p1, const Person& p2) { //sort criterion
             return p1.lastname()<p2.lastname() ||
                    (p1.lastname()==p2.lastname() &&
                     p1.firstname()<p2.firstname());
         });
    ...
}
```

## Limits of Lambdas

However, lambdas are not better in every case. Consider, for example, using a lambda to specify the sorting criterion for associative containers:

```
auto cmp = [] (const Person& p1, const Person& p2) {
    return p1.lastname()<p2.lastname() ||
           (p1.lastname()==p2.lastname() &&
            p1.firstname()<p2.firstname());
};
```

```
...
std::set<Person, decltype(cmp)> coll(cmp);
```

Because you need the type of the lambda for the declaration of the set, decltype (see Section 3.11.1, page 32) must be used, which yields the type of a lambda object, such as cmp. Note that you also have to pass the lambda object to the constructor of coll; otherwise, coll would call the default constructor for the sorting criterion passed, and by rule lambdas have no default constructor and no assignment operator.11 So, for a sorting criterion, a class defining the function objects might still be more intuitive. Another problem of lambdas is that they can't have an internal state held over multiple calls of a lambda. If you need such a state, you have declare object or variable in the outer scope and pass it by-reference with a capture into the lambda. In contrast, function objects allow you to encapsulate an internal state (see Section 10.3.2, page 500, for more details and examples). Nevertheless, you can also use lambdas to specify a hash function and/or equivalence criterion of unordered containers. See Section 7.9.7, page 379, for an example.

## 6.10 Function Objects

Functional arguments for algorithms don't have to be functions. As seen with lambdas, functional arguments can be objects that behave like functions. Such an object is called a *function object*, or *functor*.12 Instead of using a lambda, you can define a function object as an object of a class that provides a *function call operator*. This was possible even before C++11.

### 6.10.1 Definition of Function Objects

Function objects are another example of the power of generic programming and the concept of pure abstraction. You could say that anything that *behaves* like a function *is* a function. So, if you define an object that behaves as a function, it can be used like a function.

So, what is the behavior of a function? A functional behavior is something that you can call by using parentheses and passing arguments. For example:

```
function [arg1, arg2]; // a function call
```

If you want objects to behave this way, you have to make it possible to "call" them by using parentheses and passing arguments. Yes, that's possible (rarely are things not possible in C++). All you have to do is define operator () with the appropriate parameter types:

```
class X {
public:
// define "function call" operator:
return-value operator() (arguments) const;
...;
};
```

Now you can use objects of this class to behave like a function that you can call:

```
X fo;
fo(arg1,arg2); // call operator () for function object fo
```

The call is equivalent to:
fo.operator()(arg1,arg2); // call operator () for function object fo

The following is a complete example. This is the function object version of a previous example (see Section 6.8.1, page 224) that did the same with an ordinary function:

```
// stl/foreach2.cpp
#include <vector>
#include <algorithm>
#include <iostream>
using namespace std;

// simple function object that prints the passed argument
class PrintInt {
public:
 void operator() (int elem) const {
 cout << elem << ' ';
 }
};

int main()
{
 vector<int> coll;

 // insert elements from 1 to 9
 for (int i=1; i<=9; ++i) {
 coll.push_back(i);
 }

 // print all elements
 for_each (coll.begin(), coll.end(), // range
 PrintInt()); // operation
 cout << endl;
}
```

The class PrintInt defines objects for which you can call operator() with an int argument. The expression
PrintInt()
in the statement

```
for_each (coll.begin(), coll.end(),
              PrintInt());
```

creates a temporary object of this class, which is passed to the for_each() algorithm as an argument. The for_each() algorithm is written like this:

```
namespace std {
template <typename Iterator, typename Operation>
Operation for_each (Iterator act, Iterator end, Operation op)
{
while (act != end) { // as long as not reached the end
op(*act); // call op() for actual element
++act; // move iterator to the next element
}
return op;
}
}
```

for_each() uses the temporary function object op to call op(*act) for each element act. If op is an ordinary function, for_each() simply calls it with *act as an argument. If op is a function object, for_each() calls its operator() with *act as an argument. Thus, in this example program, PrintInt::operator()(*act)

You may be wondering what all this is good for. You might even think that function objects look strange, nasty, or nonsensical. It is true that they do complicate code. However, function objects are more than functions, and they have some advantages:

- 1. Function objects are "functions with state". Objects that behave like pointers are smart pointers. This is similarly true for objects that behave like functions: They can be "smart functions" because they may have abilities beyond operator(). Function objects may have other member functions and attributes. This means that function objects have a state. In fact, the same functionality, represented by two different function objects of the same type, may have different states at the same time. This is not possible for ordinary functions. Another advantage of function objects at that is you can initialize them at runtime before you use/call them.

- 2. Each function object has its own type. Ordinary functions have different types only when their signatures differ. However, function objects can have different types even when their signatures are the same. In fact, each functional behavior defined by a function object has its own type. This is a significant improvement for generic programming using templates because you can pass functional behavior as a template parameter. Doing so enables containers of different types to use the same kind of function object as a sorting criterion, ensuring that you don't assign, combine, or compare collections that have different sorting criteria. You can even design hierarchies of function objects so that you can, for example, have different, special kinds of one general criterion.

- 3. Function objects are usually faster than ordinary functions. The concept of templates usually allows better optimization because more details are defined at compile time. Thus, passing function objects instead of ordinary functions often results in better performance.
