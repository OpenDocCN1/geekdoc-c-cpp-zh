
illustrates this relationship.

The design of these iterators is meant to make it especially easy to traverse a container with a For loop. What **end** returns is actually an iterator referring to a point just beyond the last element. Similarly, the iterator returned by **rend** refers to a position just before the start of the container. As we’ll see, this odd-sounding convention simplifies the termination condition in For loops. Be aware, however, that you cannot use the values returned by **end** and **rend** to directly access the ends of the container.

With random-access containers (such as **deque** and **vector**), the arithmetic operators + and - can be applied to iterators, just as we would use them with array indexes to compute the location of another element. Many C++ programmers think of an iterator as just another kind of pointer. In reality, the STL classifies a pointer the other way around—as a kind of iterator. Keep in mind that an iterator is an object. Not only does it provide extra operations, but it may also have restrictions that constrain its capabilities as compared to the capabilities of a pointer. For example, a unidirectional data structure limits its iterators to forward motion alone.

One very important aspect of iterators is the fact that they remain valid only as long as the contents of the container do not change. When an element is inserted into or deleted from a container, its iterators become invalid because C++ doesn’t guarantee how the contents of a container are arranged after a change has occurred. The idea is that STL implementors are free to reorganize the data so as to improve efficiency. The container class cannot keep track of every iterator that’s pointing to it, so there is no way to update these iterators when a change takes place.

Each iterator must be declared for the specific type of container with which it will be used. For example, if we need iterators for a list of strings, we would declare them as follows:

```
list<string>::iterator place; // Create a forward iterator
list<string>::reverse_iterator rplace; // Create a reverse iterator
```

## The vector Template

Our tour of the STL’s containers begins with one that, in the abstract, is very easy to understand. The **vector** class template implements an array. Why would we want another way to define an array? Well, there is one more thing about **vector**—it doesn’t have to be fixed in size. As a consequence, we don’t have to worry about subarray processing or decide how big to make the array when we declare it. Otherwise, however, you can almost directly substitute this container for the built-in array.

We say “almost” because a **vector** is an object rather than a built-in structure. Thus we must be instantiated with a constructor at run time. For this reason, we cannot declare it using an initialization list, as we can an array. Here are some simple calls to **vector** constructors:

```
vector<int> intVec(20); // A vector holding 20 integers,
                        // all initialized to 0
vector<string> noSizeVec; // A vector holding 0 strings
```

The first statement makes sense—it’s similar to writing this code:

```
int intVec[20];
```

But why would we want to declare a **vector** with no space in it? The reason is that a **vector** automatically expands to hold as much data as we put into it. Thus, if we don’t have any idea of how many strings we will put into **noSizeVec**, we simply declare it with no elements and let the structure grow as we insert values.

If a **vector** always adjusts its size to hold the data, why do we ever need to bother with specifying a size? The answer is that this flexibility comes at a price. Every time a **vector** grows, it can take quite a bit of work. The underlying implementation is an array, and the template simply allocates a new, larger array and moves the old contents into it. Thus, when we know a maximum size in advance, it makes sense to indicate that value in the constructor.

Let’s see an example of a **vector** in action. In Chapter 11, we wrote a demonstration program that allows the user to look up the number of occupants in a given apartment. Here is that program rewritten to use a **vector** directly with the changes highlighted. Recall that we fixed the number of apartments at 10.

```
// ********************************************************************
//  This program allows a building owner to look up how many
//  occupants are in a given apartment
// ********************************************************************

#include <iostream>
#include <fstream>    // For file I/O
#include <vector>     // For vector template
using namespace std;

const int BUILDING_SIZE = 10; // Number of apartments

int main()
{
    vector<int> occupants(BUILDING_SIZE); // occupants[i] is the number of
                                          //  occupants in apartment i

    int totalOccupants;   // Total number of occupants
    int counter;          // Loop control and index variable
    int apt;              // An apartment number
    ifstream inFile;      // File of occupant data (one
                          //  integer per apartment)

    inFile.open("apt.dat");
    totalOccupants = 0;
    for (counter = 0; counter < BUILDING_SIZE; counter++)
    {
        inFile >> occupants[counter];
        totalOccupants = totalOccupants + occupants[counter];
    }
    cout << "No. of apts. is " << BUILDING_SIZE << endl
         << "Total no. of occupants is " << totalOccupants << endl;

    cout << "Begin apt. lookup..." << endl;
    do
    {
        cout << "Apt. number (1 through " << BUILDING_SIZE
             << " or 0 to quit): ";
        cin >> apt;
        if (apt > 0)
            cout << "Apt. " << apt << " has " << occupants[apt-1]
                 << " occupants" << endl;
    } while (apt > 0);

    return 0;
}
```

As you can see, the **vector** almost directly replaces the array. Because the class overloads the [] operator, we can access the elements using index notation, both in storing values in the **vector** and in retrieving them. Our example, however, doesn't fully illustrate the potential power of the **vector** template. Let's rewrite the program so that it grows the **vector** to hold as much apartment data as is on the input file. Of course, we have to change the loop from a For to a While, testing the state of the inFile stream and using a priming read. The constant BUILDING_SIZE is no longer useful, so we remove it. But how do we determine the size value to output? We use the vector size method. For example: cout << "No. of appts. is " << occupants.size() << endl;

Well, that's simple enough. But what about adding elements to the vector? For that we have to call the push_back method, which appends the element passed as its argument to the end of the vector, increasing its size if necessary.

In the original program, we didn't check whether the apartment number input by the user was in the valid range. We could use the size method again, with an If statement that guards the access to occupants[apt-1], but that solution also ignores another useful feature of vector. If we use the at method instead of index access, the range is automatically checked, and we can easily catch an out_of_range exception (remember that we have to include <stdexcept> to access this exception class).

Here then, is the revised code with the changes highlighted, followed by a new data file containing 18 values, and the output from a sample run.

```
//********************************************************************
// This program allows a building owner to look up how many
// occupants are in a given apartment
//********************************************************************
#include <iostream>
#include <fstream>    // For file I/O
#include <vector>     // For vector template
#include <stdexcept>  // For out of range exception
using namespace std;

int main()
{
    vector<int> occupants;    // occupants vector with 0 elements
    int totalOccupants;       // Total number of occupants
    int apt;                  // An apartment number
    int aptOccupants;         // Occupants in one apartment
    ifstream inFile;          // File of occupant data (one
                              // integer per apartment)

    inFile.open("apt.dat");
    totalOccupants = 0;
    inFile >> aptOccupants;
    while (inFile)
    {
        occupants.push_back(aptOccupants);
        totalOccupants = totalOccupants + aptOccupants;
        inFile >> aptOccupants;
    }
    cout << "No. of apts. is " << occupants.size() << endl
         << "Total no. of occupants is " << totalOccupants << endl;

    cout << "Begin apt. lookup..." << endl;

    do
    {
        cout << "Apt. number (1 through " << occupants.size()
             << ", or 0 to quit): ";
        cin >> apt;
        if (apt > 0)
        {
            try
            {
                cout << "Apt. " << apt << " has " << occupants.at(apt-1)
                     << " occupants" << endl;
            }
            catch(out_of_range)
            {
                cout << "Invalid apartment number. Enter *";
            }
        }
    } while (apt > 0);

    return 0;
}
```

Data file:
