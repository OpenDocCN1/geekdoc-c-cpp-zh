
are required and are likely to be used, so when the default implementation that the compiler supplies will not suffice, you must provide your own implementation.

Note that the STL can make use of a move constructor and a move assignment operator when they are provided in a class, so the performance of your class may be increased if you implement these as well.

Let's try an example.

## TRY IT OUT Storing Objects in a Vector

In this example you create `Person` objects that represent individuals by their name. Just to make it more interesting, I'm going to pretend that you have never heard of the `string` class, so you are stuck with using null-terminated strings to store names. This means you have to take care how you implement the class if you want to store objects in a `vector<Person>` container. In general, such a class might have lots of different data members relating to a person, but I'll keep it simple with just their first and second names.

Here's the definition of the `Person` class:

```cpp
// Person.h
// A class defining people by their names
#pragma once
#include <string>
#include <iostream>
using std::cout;
using std::endl;

class Person
{
public:
	// Constructor, includes no-arg constructor
	Person(const char* first = "John", const char* second = "Doe")
	{
		initName(first, second);
	}

	// Copy constructor
	Person(const Person& p)
	{
		initName(p.firstname, p.secondname);
	}

	// Destructor
	~Person()
	{
		delete[] firstname;
		delete[] secondname;
	}

	// Assignment operator
	Person& operator=(const Person& p)
	{
		// Deal with p = p assignment situation
		if (this == &p)
			return *this;

		delete[] firstname;
		delete[] secondname;
		initName(p.firstname, p.secondname);
		return *this;
	}

	// Less-than operator
	bool operator<(const Person& p)
	{
		int result(strcmp(secondname, p.secondname));
		if(result == 0 && strcmp(firstname, p.firstname) < 0)
			return true;
		return false;
	}

	// Output a person
	void showPerson() const
	{
		cout << firstname << " " << secondname << endl;
	}

private:
	char* firstname;
	char* secondname;

	// Private helper function to avoid code duplication
	void initName(const char* first, const char* second)
	{
		size_t length(strlen(first)+1);
		firstname = new char[length];
		strcpy_s(firstname, length, first);
		length = strlen(second)+1;
		secondname = new char[length];
		strcpy_s(secondname, length, second);
	}
};
```

The #pragma once directive is there to ensure that the header does not get included in a program more than once.

The private initName() function is there because the constructors and the assignment operator function need to carry out the same operations to initialize the class data members. Using this helper function avoids having three occurrences of the same code.

Because the Person class allocates memory dynamically to store the first and second names of a person, you must implement the destructor to release the memory when an object is destroyed. You must also implement the assignment operator because this involves more memory allocation. Note the code at the beginning for dealing with the a = a assignment situation. Assigning an object to itself can arise in ways that are less than obvious, and can cause problems if you don't implement the operator=() function to take account of this.

The showPerson() function is a convenience function for outputting an entire name. It is declared as const to allow it to work with const and non-const Person objects. The operator<<() function is there for use later.

The program to store Person objects in a vector looks like this:

![](img/cd2ccde59e96c04ece6f9813fb59cffa_707_0.png)

```cpp
// Ex10_02.cpp
// Storing objects in a vector
#include <iostream>
#include <vector>
#include "Person.h"

using std::cin;
using std::cout;
using std::endl;
using std::vector;

int main()
{
   vector<Person> people;              // Vector of Person objects
   const size_t maxLength(50);
   char firstname[maxLength];
   char secondname[maxLength];

   // Input all the people
   while(true)
   {
      cout << "Enter a first name or press Enter to end: ";
      cin.getline(firstname, maxLength, '\n');
      if(strlen(firstname) == 0)
         break;
      cout << "Enter the second name: ";
      cin.getline(secondname, maxLength, '\n');
      people.push_back(Person(firstname, secondname));
   }

   // Output the contents of the vector
   cout << endl;
   auto iter(people.begin());
   while(iter != people.end())
      iter++->showPerson();

   return 0;
}
```

Here's an example of some output from this program:

```
Enter a first name or press Enter to end: Jane
Enter the second name: Fonda
Enter a first name or press Enter to end: Bill
Enter the second name: Cosby
Enter a first name or press Enter to end: Sally
Enter the second name: Field
Enter a first name or press Enter to end: Mae
Enter the second name: West
Enter a first name or press Enter to end: Oliver
Enter the second name: Hardy
Enter a first name or press Enter to end:

Jane Fonda
Bill Cosby
Sally Field
Mae West
Oliver Hardy
```

### How It Works

You create a vector to store Person objects like this:

```cpp
vector<Person> people;     // Vector of Person objects
```

You then create two arrays of type char[] that you'll use as working storage when reading names from the standard input stream:

```cpp
const size_t maxLength(50);
char firstname[maxLength];
char secondname[maxLength];
```

Each array accommodates a name up to maxLength characters long, including the terminating null.

You read names from the standard input stream in an indefinite loop:

```cpp
while(true)
{
    cout << "Enter a first name or press Enter to end: ";
    cin.getline(firstname, maxLength, '\n');
    if(strlen(firstname) == 0)
        break;
    cout << "Enter the second name: ";
    cin.getline(secondname, maxLength, '\n');
    people.push_back(Person(firstname, secondname));
}
```

You read each name using the getline() member function for cin. This reads characters until a newline character is read, or until maxLength-1 characters have been read. This ensures that you don't overrun the capacity of the input array because both arrays have maxLength elements, allowing for strings up to maxLength-1 characters plus the terminating NULL. When an empty string is entered for the first name, the loop ends.

You create the Person object in the expression that is the argument to the push_back() function. This adds the objects to the end of the vector.

The last step is to output the contents of the vector:

```cpp
cout << endl;
auto iter(people.begin());
while(iter != people.end())
    iter++->showPerson();
```

Here you use an iterator of type vector<Person>::iterator to output the elements of the vector with the type deduced automatically from the initial value. Within the body of the while loop, you output the element that the iterator points to, and then you increment the iterator using the postfix increment operator. The loop continues as long as iter is not equal to the iterator returned by end().

## Sorting Vector Elements

The sort() function template that is defined in the algorithm header will sort a sequence of objects identified by two random access iterators that point to the first and one-past-the-last objects in the sequence. Note that random access iterators are essential; iterators with lesser capability will not suffice. The sort() function template uses the < operator to order the elements. Thus, you can use the sort() template to sort the contents of any container that provides random access iterators, as long as the objects it contains can be compared using the less-than operator.

In the previous example, you implemented operator<() in the Person class, so you can sort a sequence of Person objects. Here's how you could sort the contents of the vector<Person> container:

```cpp
sort(people.begin(), people.end());
```

This sorts the contents of the vector in ascending sequence. You can add an #include directive for algorithm, and put the statement in main() before the output loop, to see the sort in action. You'll also need a using declaration for std::sort.

Note that you can use the sort() template function to sort() arrays. The only requirement is that the < operator should work with the type of elements stored in the array. Here's a code fragment showing how you could use it to sort an array of integers:

```cpp
const size_t max(100);
int data[max];
cout << "Enter up to " << max << " non-zero integers. Enter 0 to end." << endl;
int value(0);
size_t count(0);
for(size_t i = 0 ; i<max ; i++) // Read up to max integers
{
   cin >> value; // Read a value
   if(value == 0) // If it is zero,
      break; // We are done
   data[count++] = value;
}
sort(data, data+count); // Sort the integers
```

Note how the pointer marking the end of the sequence of elements that are to be sorted must still be one past the last element.

When you need to sort a sequence in descending order, you can use a version of the sort() algorithm that accepts a function object that is a binary predicate, as the third argument to the function. The functional header defines a complete set of types for comparison predicates:

```cpp
less<T> less_equal<T> equal<T> greater_equal<T> greater<T>
```
