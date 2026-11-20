
This statement defines a priority queue based on a deque<int> container, with elements being inserted using a function object of type greater<int>. The elements in this priority queue will be in descending sequence, with the smallest element at the top. The three template parameters are the element type, the container to be used as a base, and the type for the predicate to be used for ordering the elements.

You could omit the third template parameter if you want the default predicate to apply, which will be less<int> in this case. If you want a different predicate but want to retain the default base container, you must explicitly specify it, like this:

```
priority_queue<int, vector<int>, greater<int>> numbers;
```

This specifies the default base container vector<int> and a new predicate type, greater<int>, to be used to determine the ordering of elements.

## TRY IT OUT Using a Priority Queue Container

In this example you store Person objects in the container, with the Person class defined this time to hold the names as type string:

```
// Person.h
// A class defining a person
#pragma once
#include <iostream>
#include <string>
using std::cout;
using std::endl;
using std::string;

class Person
{
public:
  Person(const string first, const string second)
  {
    firstname = first;
    secondname = second;
  }

  // No-arg constructor
  Person() {}

  // Copy constructor
  Person(const Person& p)
  {
    firstname = p.firstname;
    secondname = p.secondname;
  }

  // Less-than operator
  bool operator<(const Person& p)const
  {
    if(secondname < p.secondname ||
        ((secondname == p.secondname) && (firstname < p.firstname)))
    return true;
    return false;
  }
// Greater-than operator
bool operator>(const Person& p) const
{
return p < *this;
}
// Output a person
void ShowPerson() const
{
cout << secondname << " " << firstname << endl;
}
private:
string firstname;
string secondname;
};
```

Note that the > operator is overloaded here. This will make it possible to put objects in a priority queue that is ordered in either ascending or descending sequence.

Here's the program that stores Person objects in a priority queue:

![](img/285328c3dc38864544b261ce1963585c_732_0.png)

```
// Ex10_08.cpp
// Exercising a priority queue container
#include <iostream>
#include <vector>
#include <queue>
#include <functional>
#include "Person.h"
using std::cin;
using std::cout;
using std::endl;
using std::vector;
using std::priority_queue;
using std::greater;
int main()
{
priority_queue<Person, vector<Person>, greater<Person>> people;
string first, second;
while(true)
{
cout << "Enter a first name or press Enter to end: ";
getline(cin, first);
if(first.empty())
    break;
cout << "Enter a second name : ";
getline(cin, second);
people.push(Person(first, second));
}
cout << endl << "There are " << people.size()
<< " people in the queue."
<< endl << endl;
cout << "The names that you entered are:" << endl;
while(!people.empty())
{
people.top().showPerson();
people.pop();
}
return 0;
}
```

code snippet Ex10_08.cpp

Typical output from this example looks like this:

```
Enter a first name or press Enter to end: Oliver
Enter a second name: Hardy
Enter a first name or press Enter to end: Stan
Enter a second name: Laurel
Enter a first name or press Enter to end: Harold
Enter a second name: Lloyd
Enter a first name or press Enter to end: Mel
Enter a first name or press Enter to end: Brad
Enter a first name or press Enter to end: Pitt
Enter a first name or press Enter to end:

There are 5 people in the queue.

The names that you entered are:
Mel Gibson
Oliver Hardy
Stan Laurel
Harold Lloyd
Brad Pitt
```

## How It Works

The Person class is simpler than in the earlier version because the names are stored as string objects, and no dynamic memory allocation is necessary. You no longer need to define the assignment operator, as the default will be fine. Defining the < operator function is sufficient to allow Person objects to be stored in a default priority queue, and the overloaded > operator will permit Person objects to be ordered using the greater<Person> predicate type.

You define the priority queue in main() like this:

```
priority_queue< Person, vector<Person>, greater<Person>> people;
```

Because you want to specify the third template type parameter, you must supply all three, even though the base container type is the default. Incidentally, don't confuse the *type argument* you are using in the template instantiation here, `greater<Person>`, with the *object*, `greater<Person>()`, that you might supply as an argument to the `sort()` algorithm.

Of course, the third parameter to the priority queue template that defines the predicate for ordering the objects does not have to be a template type. You could use your own function object type as long as it has a suitable implementation of `operator()()` in the class:

```cpp
// function_object.h
#pragma once
#include <functional>
#include "Person.h"
using std::binary_function;

class PersonComp: binary_function<Person, Person, bool>
{
public:
    result_type operator()(const first_argument_type& p1,
                           const second_argument_type& p2) const
    {
        return p1 > p2;
    }
};
```

For function objects that work with the STL, a binary predicate must implement `operator()()` with two parameters, and if you want the predicate to work with function adapters, your function object type must have an instance of the `binary_function<Arg1Type, ArgType, ResultType>` template as a base. Although you will typically make both arguments to a predicate of the same type, the base class does not require it, so when it is meaningful, your predicates can apply to arguments of different types.

If you don't want to use your function objects with function adapters, you could define the type as:

```cpp
// function_object.h
#pragma once
#include "Person.h"

class PersonComp
{
public:
    bool operator()(const Person& p1, const Person& p2) const
    {
        return p1 > p2;
    }
};
```

With this function object type, you could define the priority queue object as:

```
priority_queue<Person, vector<Person>, PersonComp> people;
```

You read names from the standard input stream in an indefinite while loop:

```
while(true)
{
    cout << "Enter a first name or press Enter to end: ";
    getline(cin, first);
    if(first.empty())
        break;
    cout << "Enter a second name: ";
    getline(cin, second);
    people.push(Person(first, second));
}
```

An empty first name will terminate the loop. After reading a second name, you create the Person object in the argument expression to the push() function that adds the object to the priority queue. It will be inserted at a position determined by a greater<Person>() predicate. This will result in the objects being ordered in the priority queue with the smallest at the top. You can see from the output that the names are in ascending sequence.

After outputting the number of objects in the queue using the size() function, you output the contents of the queue in a while loop:

```
while(!people.empty())
{
    people.top().showPerson();
    people.pop();
}
```

The top() function returns a reference to the object at the front of the queue, and you use this reference to call the showPerson() function to output the name. You then call pop() to remove the element at the front of the queue; unless you do this, you can't access the next element.

When the loop ends, the priority queue will be empty. There's no way to access all the elements and retain them in the queue. If you want to keep them, you would have to put them somewhere else — perhaps in another priority queue.

## Stack Containers

The stack<> container adapter template is defined in the stack header and implements a pushdown stack based on a deque<> container by default. A pushdown stack is a last-in first-out storage mechanism where only the object that was added most recently to the stack is accessible.

Here's how you can define a stack:

```
stack<Person> people;
```

This defines a stack to store Person objects.
