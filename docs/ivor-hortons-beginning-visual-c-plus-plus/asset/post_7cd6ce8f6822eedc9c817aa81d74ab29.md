
You also have the possibility to use iterators:

```
deque<Person>::iterator iter;
for(iter = people->begin() ; iter < people->end() ; ++iter)
    Console::WriteLine(L"{0}", *iter);
```

The iterator type is defined in the deque<Person> class, as in native STL. The loop is very similar to a native STL iterator loop, but when you dereference the iterator, you get a handle to the element to which the iterator points. This gives a clue as to why the for each loop iterates over handles — because it uses an iterator.

Just to complete the set, let's see a sequence container storing elements that are value types.

## TRY IT OUT Storing Value Types in a List

This time you will use a list as the container and store values of type double. You will also try out the sort() member of the list<T> container.

```
// Ex10_18.cpp Storing value class objects in a list
#include "stdafx.h"
#include <cliext/list>

using namespace System;
using namespace cliext;

int main(array<System::String ^> ^args)
{
    array<double>^ values = { 2.5, -4.5, 6.5, -2.5, 2.5, 7.5, 1.5, 3.5 };
    list<double>^ data = gcnew list<double>();
    for(int i = 0 ; i<values->Length ; i++)
        data->push_back(values[i]);

    Console::WriteLine(L"The list contains: ");
    for each(double value in data)
        Console::Write(L"{0} ", value);
    Console::WriteLine();

    data->sort(greater<double>());
    Console::WriteLine(L"After sorting the list contains: ");
    for each(double value in data)
        Console::Write(L"{0} ", value);
    Console::WriteLine();

    return 0;
}
```

code snippet Ex10_18.cpp

Here is the output from this example:

The list contains:
2.5 -4.5 6.5 -2.5 2.5 7.5 1.5 3.5
After sorting the list contains:
7.5 6.5 3.5 2.5 2.5 1.5 -2.5 -4.5

## How It Works

You first create a handle to a list<T> object with this statement:

```
list<double>^ data = gcnew list<double>();
```

The elements to be stored are of type double, so the template type parameter is the same as for the native STL list.

The elements from the values array are stored in the data container in a loop:

```
for(int i = 0 ; i<sizeof values/sizeof values[0] ; i++)
    data->push_back(values[i]);
```

This is a straightforward loop that indexes through the values array and passes each element to the push_back() function for the list. Of course, you could also use a for each loop for this:

```
for each(double value in values)
    data->push_back(value);
```

You could also have initialized the list container with the contents of the values array:

```
list<double>^ data = gcnew list<double>(values);
```

Once the elements have been inserted into the list, and the list contents have been written to the standard output stream, you sort the contents of the list using the sort() function that is defined in the list<double> class:

```
data->sort(greater<double>());
```

The sort() function will use the default function object, less<double>(), to sort the list, unless you specify an alternative function object as the argument to the function. Here you specify greater<double>() as the function object to be used, sorting the contents of the list in descending sequence. Finally, you output the contents of the list to confirm that the sort does work as it should.

## Using Associative Containers

All the associative containers in STL/CLR work in essentially the same way as the equivalent native STL containers, but there are some important small differences, generally to do with how pairs are represented.

First, the type of an element that you store in a map of type

```
map<K, T>
```

in native STL is of type pair<K, T>, but in an STL/CLR map container it is of type map<K, T>::value_type, which is a value type. This implies that you can no longer use the make_pair() function to create a map entry in STL/CLR. Instead you use the static make_value() function that is defined in the map<K, T>:: class.

Second, the insert() function that inserts a single element in a map<K, T>, returns a value of type pair<map<K, T>::iterator, bool> for a native STL container, whereas for an STL/CLR map<K, T> container, the insert() function returns an object of type

```
map<K, T>::pair_iter_bool
```

which is a reference type. An object of type map<K, T>::pair_iter_bool has two public fields, first and second. first is a handle to an iterator of type

```
map<K, T>::iterator^
```

and second is of type bool. If second has the value true, then first points to the newly inserted element; otherwise it points to an element that already exists in the map with the same key.

I'll take one example to illustrate how associative containers in the STL/CLR work, and reproduce Ex10_11 as a C++/CLI program.

## TRY IT OUT Implementing a Phone Book Using a Map

This example works in more or less the same way as the native STL example you saw earlier, Ex10_11. First, you must define a suitable version of the ref class Person that will represent keys in the map:

```
// Person.h
// A class defining a person
#pragma once
using namespace System;

ref class Person
{
public:
    Person() : firstname(L""), secondname(L"") {}

    Person(String^ first, String^ second) :
        firstname(first), secondname(second) {}

    // Destructor
    ~Person() {}

    // Less-than operator
    bool operator<(Person^ p)
    {
        if(String::Compare(secondname, p->secondname) < 0 ||
           (String::Compare(secondname, p->secondname) == 0 &&
            String::Compare(firstname, p->firstname) < 0))
            return true;
        return false;
    }

    // String representation of a person
    virtual String^ ToString() override
    {
        return firstname + L" " + secondname;
    }

private:
    String^ firstname;
    String^ secondname;
};
```

The operator<() member is essential because you will use Person objects as keys in the map, and to store a key/object pair, the map has to be able to compare keys.

Here is the content of Ex10_19.cpp, including the same helper functions as the native STL version:

![](img/285328c3dc38864544b261ce1963585c_788_0.png)

// Ex10_19.cpp
// Storing phone numbers in a map
#include "stdafx.h"
#include "Person.h"
#include <cliext/map>

using namespace System;
using namespace cliext;

// Read a Person from standard input
Person^ getPerson()
{
    String^ first;
    String^ second;
    Console::Write(L"Enter a first name: ");
    first = Console::ReadLine();
    Console::Write(L"Enter a second name: ");
    second = Console::ReadLine();
    return gcnew Person(first->Trim(), second->Trim());
}

// Add a new entry to a phone book
void addEntry(map<Person^, String^>^ book)
{
    map<Person^, String^>::value_type entry; // Stores a phone book entry
    String^ number;
    Person^ person = getPerson();

    Console::Write(L"Enter the phone number for {0}: ", person);
    number = Console::ReadLine()->Trim();

    entry = book->make_value(person, number);
    map<Person^, String^>::pair_iter_bool pr = book->insert(entry);
    if(pr.second)
        Console::WriteLine(L"Entry successful.");
    else
        Console::WriteLine(L"Entry exists for {0}. The number is {1}",
            person, pr.first->second);
}

// List the contents of a phone book
void listEntries(map<Person^, String^>^ book)
{
    if(book->empty())
    {
        Console::WriteLine(L"The phone book is empty.");
        return;
    }
    map<Person^, String^>::iterator iter;
    for(iter = book->begin(); iter != book->end(); ++iter)
    {
        Console::WriteLine(L"{0, -30}{1, -12}",
            iter->first, iter->second);
    }
}

// Retrieve an entry from a phone book
void getEntry(map<Person^, String^>^ book)
{
    Person^ person = getPerson();
    map<Person^, String^>::const_iterator iter = book->find(person);
    if(book->end() == iter)
        Console::WriteLine(L"No entry found for {0}", person);
    else
        Console::WriteLine(L"The number for {0} is {1}", person, iter->second);
}

// Delete an entry from a phone book
void deleteEntry(map<Person^, String^>^ book)
{
    Person^ person = getPerson();
    map<Person^, String^>::iterator iter = book->find(person);
    if(book->end() == iter)
    {
        Console::WriteLine(L"No entry found for {0}", person);
    }
    else
    {
        book->erase(iter);
        Console::WriteLine(L"{0} erased.", person);
    }
}
int main(array<System::String^>^ args)
{
    map<Person^, String^>^ phonebook = gcnew map<Person^, String^>();
    String^ answer;
    while(true)
    {
        Console::Write(L"Do you want to enter a phone book entry(Y or N): ");
        answer = Console::ReadLine()->Trim();
        if(Char::ToUpper(answer[0]) == L'N')
        {
            break;
        }
        addEntry(phonebook);
    }
}
