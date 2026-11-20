
Because you want to specify the third template type parameter, you must supply all three, even though the base container type is the default. Incidentally, don't confuse the type argument you are using in the template instantiation here, greater<>, with the object, greater<>(), that you might supply as an argument to the sort() algorithm.

Of course, the third parameter to the priority queue template does not have to be a template type. You could use your own function object type as long as it has a suitable implementation of operator()() in the class. For example:

```cpp
// function_object.h
#pragma once
#include <functional>
#include "Person.h"

class PersonComp : public std::binary_function<Person, Person, bool>
{
public:
    result_type operator()(const first_argument_type& p1,
                           const second_argument_type& p2) const
    {
        return p1 > p2;
    }
};
```

For function objects that work with the STL, a binary predicate must implement operator()() with two parameters, and if you want the predicate to work with function adapters, your function object type must have an instance of the binary_function<Arg1Type, Arg2Type, ResultType> template as a base. Although you will typically make both arguments to a binary predicate of the same type, the base class does not require it, so when it is meaningful, your predicates can apply to arguments of different types.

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

```cpp
std::priority_queue<Person, std::vector<Person>, PersonComp> people;
```

You read names from the standard input stream in an indefinite while loop:

```cpp
while(true)
{
    std::cout << "Enter a first name or press Enter to end: ";
    std::getline(std::cin, first);
    if(first.empty())
        break;
    std::cout << "Enter a second name: ";
    std::getline(std::cin, second);
    people.push(Person(first, second));
}
```

An empty first name will terminate the loop. After reading a second name, you create the Person object in the argument expression to the push() function that adds the object to the priority queue. It will be inserted at a position determined by a greater<> predicate. This will result in the objects being ordered with the smallest at the top. You can see from the output that the names are in ascending sequence based on the second name.

After outputting the number of objects in the queue using the size() function, you output the contents of the queue in a while loop:

```cpp
while(!people.empty())
{
    people.top().showPerson();
    people.pop();
}
```

The top() function returns a reference to the object at the front of the queue, and you use this reference to call showPerson() to output the name. You then call pop() to remove the element at the front of the queue; unless you do this, you can't access the next element.

When the loop ends, the priority queue will be empty. There's no way to access all the elements and retain them in the queue. If you want to keep them, you would have to put them somewhere else — perhaps in another priority queue.

## Stack Containers

The stack<> adapter template is defined in the stack header and implements a pushdown stack based on a deque<> container by default. A pushdown stack is a last-in first-out storage mechanism where only the object that was added most recently is accessible.

Here's how you can define a stack:

```cpp
std::stack<Person> people;
```

This defines a stack to store Person objects.

The base container can be any sequence container that supports the operations back(), push_back(), and pop_back(). You could define a stack based on a list like this:

```cpp
std::stack<std::string, std::list<std::string>> names;
```

The first template argument is the element type as before, and the second is the container type to be used as a base for the stack.

There are only five operations available with a stack<T> container, and they are shown in the following table.

| FUNCTION | DESCRIPTION |
| :--- | :--- |
| top() | Returns a reference to the element at the top of the stack. If the stack is empty, then the value returned is undefined. You can assign the reference returned to a const or non-const reference and if it is assigned to the latter, you can modify the object in the stack. |
| push() | Adds the element specified by the argument to the top of the stack. |
| pop() | Removes the element at the top of the stack. |
| size() | Returns the number of elements in the stack. |
| empty() | Returns true if the stack is empty and false otherwise. |

As with the other containers provided through container adapters, you cannot use iterators to access the contents. Let's see a stack working.

### TRY IT OUT Using a Stack Container

This example stores Person objects in a stack. The Person class is the same as in the previous example, so I won't repeat the code here.

```cpp
// Ex10_10.cpp
// Exercising a stack container
#include <iostream>
#include <stack>
#include <list>
#include "Person.h"

int main()
{
  std::stack<Person, std::list<Person>> people;
  std::string first, second;
  while(true)
  {
    std::cout << "Enter a first name or press Enter to end: ";
    std::getline(std::cin, first);
    if(first.empty())
      break;
    std::cout << "Enter a second name: ";
    std::getline(std::cin, second);
    people.push(Person {first, second});
  }

  std::cout << "\nThere are " << people.size() << " people in the stack."
            << std::endl;
  std::cout << "\nThe names that you entered are:" << std::endl;
  while(!people.empty())
  {
    people.top().showPerson();
    people.pop();
  }
}
```

Here is an example of the output:

```
Enter a first name or press Enter to end: Gordon
Enter a second name or press Enter to end: Brown
Enter a first name or press Enter to end: Harold
Enter a second name or press Enter to end: Wilson
Enter a first name or press Enter to end: Margaret
Enter a second name or press Enter to end: Thatcher
Enter a first name or press Enter to end: Winston
Enter a second name or press Enter to end: Churchill
Enter a first name or press Enter to end: David
Enter a second name or press Enter to end: Lloyd-George
Enter a first name or press Enter to end:

There are 5 people in the stack.

The names that you entered are:
David Lloyd-George
Winston Churchill
Margaret Thatcher
Harold Wilson
Gordon Brown
```

### How It Works

The code in main() is more or less the same as in the previous example. Only the container definition is significantly different:

```cpp
std::stack<Person, std::list<Person>> people;
```

The stack container stores Person objects and is based on a list<T> container in this instance. You could also use a vector<T>, and if you omit the second type parameter, the stack will use a deque<T> container as a base.

The output demonstrates that a stack is indeed a last-in first-out container, as the order of names in the output is the reverse of the input.

## The tuple Class Template

The tuple<> class template that is defined in the tuple header is a useful adjunct to the array<> container, and to other sequence containers such as the vector<>. As its name suggests, a tuple<> object encapsulates a number of different items of different types. If you were working with fixed records from a file, or possibly from an SQL database, you could use a vector<> or an array<> container to store tuple<> objects that encapsulate the fields in a record. Let's look at a specific example.

Suppose you are working with personnel records that contain an integer employee number, a first name, a second name, and the age of the individual in years. You could define an alias for a `tuple<>` instance to encapsulate an employee record like this:

```cpp
using Record = std::tuple<int, std::string, std::string, int>;
```

An alias is very useful for reducing the verbosity of the type specification. The Record type name is the equivalent of a `tuple<>` that stores values of type `int`, `string`, `string`, and `int`, corresponding to a person's ID, first name, second name, and age. You could now define an `array<>` container to store Record objects:

```cpp
std::array<Record, 5> personnel { Record {1001, "Jean", "Jetson", 35},
 Record {1002, "Jim", "Jones", 26},
 Record {1003, "June", "Jello", 31},
 Record {1004, "Jack", "Jester", 39} };
```

This defines the personnel container, which is an array that can store five Record objects. If you wanted flexibility in the number of tuples you were dealing with, you could use a `vector<>` or a `list<>`. Here, you initialize four of the five elements in personnel from the initializer list. Here's how you might store a fifth element:

```cpp
personnel[4] = Record {1005, "Jean", "Jorell", 29};
```

This uses the index operator to access the fifth element in the array container. You also have the option of creating a `tuple<>` object using the `make_tuple()` function template:

```cpp
personnel[4] = std::make_tuple(1005, "Jean", "Jorell", 29);
```

The `make_tuple()` function creates a `tuple<>` instance that is equivalent to our Record type because the deduced type parameters are the same.

To access the fields in a tuple, you use the `get()` template function. The template parameter is the index position of the field you want, indexed from zero. The argument to the function is the tuple that you are accessing. Here's how you could list the records in the personnel container:

```cpp
std::cout << std::setiosflags(std::ios::left); // Left align output
for (const auto& r : personnel)
{
 std::cout << std::setw(10) << std::get<0>(r) << std::setw(10) << std::get<1>(r)
 << std::setw(10) << std::get<2>(r) << std::setw(10) << std::get<3>(r)
 << std::endl;
}
```

You need to include `iomanip` to compile this fragment. This outputs the fields in each tuple in personnel on a single line, with the fields left-justified in a field width of 10 characters, so it looks tidy. Note that the type parameter to the `get()` function template must be a compile-time constant. This implies that you cannot use a loop index variable as the tuple parameter, so you can't iterate over the fields in a loop at runtime. It is helpful to define some integer constants that you can use to identify the fields in a tuple in a more readable way. For example, you could define the following constants:

```cpp
const size_t ID {}, firstname {1}, secondname {2}, age {3};
```

Now you can use these variables as type parameters in `get()` function instantiations making it much clearer which field you are retrieving:
