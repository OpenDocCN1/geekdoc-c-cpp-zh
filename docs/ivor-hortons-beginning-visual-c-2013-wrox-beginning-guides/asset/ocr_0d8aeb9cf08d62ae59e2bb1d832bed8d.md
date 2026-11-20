```
#pragma once
#include <iostream>
#include <string>

class Person
{
public:
    Person(const std::string first, const std::string second) :
        firstname(std::move(first)), secondname(std::move(second)) {}

    Person()=default;

    // Less-than operator
    bool operator<(const Person& p)const
    {
        return (secondname < p.secondname ||
            (secondname == p.secondname) && (firstname < p.firstname));
    }

    // Greater-than operator
    bool operator>(const Person& p)const
    {
        return p < *this;
    }

    // Output a person
    void showPerson() const
    {
        std::cout << firstname << " " << secondname << std::endl;
    }

private:
    std::string firstname;
    std::string secondname;
};
```

The less-than and greater-than operators are implemented. This will allow objects to be placed in a priority queue that is ordered in either ascending or descending sequence.

Here's the program that stores Person objects in a priority queue:

```
// Ex10_09.cpp
// Exercising a priority queue container
#include <vector>
#include <queue>
#include <functional>
#include "Person.h"

int main()
{
    std::::priority_queue<Person, std::vector<Person>, std::greater<>> people;
    std::string first, second;
    while(true)
    {
        std::cout << "Enter a first name or press Enter to end : ";
```