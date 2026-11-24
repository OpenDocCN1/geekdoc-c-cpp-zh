are free to reorganize the data so as to improve efficiency. The container class cannot keep track of every iterator that's pointing to it, so there is no way to update these iterators when a change takes place.

Each iterator must be declared for the specific type of container with which it will be used. For example, if we need iterators for a list of strings, we would declare them as follows:

```
list<string>::iterator place; // Create a forward iterator
list<string>::reverse_iterator rplace; // Create a reverse iterator
```

# The vector Template

Our tour of the STL's containers begins with one that, in the abstract, is very easy to understand. The vector class template implements an array. Why would we want another way to define an array? Well, there is one more thing about vector—it doesn't have to be fixed in size. As a consequence, we don't have to worry about subarray processing or decide how big to make the array when we declare it. Otherwise, however, you can almost directly substitute this container for the built-in array.

We say “almost” because a vector is an object rather than a built-in structure. Thus it must be instantiated with a constructor at run time. For this reason, we cannot declare it using an initialization list, as we can an array. Here are some simple calls to vector constructors:

```
vector<int> intVec(20); // A vector holding 20 integers,
             // all initialized to 0
vector<string> noSizeVec; // A vector holding 0 strings
```

The first statement makes sense—it's similar to writing this code:

```
int intVec[20];
```

But why would we want to declare a vector with no space in it? The reason is that a vector automatically expands to hold as much data as we put into it. Thus, if we don't have any idea of how many strings we will put into noSizeVec, we simply declare it with no elements and let the structure grow as we insert values.

If a vector always adjusts its size to hold the data, why do we ever need to bother with specifying a size? The answer is that this flexibility comes at a price. Every time a vector grows, it can take quite a bit of work. The underlying implementation is an array, and the template simply allocates a new, larger array and moves the old contents into it. Thus, when we know a maximum size in advance, it makes sense to indicate that value in the constructor.

Let's see an example of a vector in action. In Chapter 11, we wrote a demonstration program that allows the user to look up the number of occupants in a given apartment. Here is that program rewritten to use a vector directly with the changes highlighted. Recall that we fixed the number of apartments at 10.