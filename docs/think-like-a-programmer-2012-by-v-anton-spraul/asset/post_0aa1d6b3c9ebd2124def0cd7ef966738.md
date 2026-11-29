
each of which will involve looping about 50 times for the average case. So instead of 100 steps, which would be efficient, this could require about 5,000 steps, which is very inefficient.

## When to Search for a Component

We have now arrived at the real problem. Providing client access to collection members for traversals is easy; providing such access efficiently is not. We could, of course, try to solve this problem using only our own problem-solving ability, but we would reach the solution much faster if we could use a component. The first step in finding a previously unknown component that can aid our solution is assuming that such a component actually exists. Put another way, you won't find a component unless you start searching for one. Therefore, to maximize the benefit of components, you need to be on the lookout for situations where they can help. When you find yourself stuck on some aspect of the problem, try the following:

- 1. Restate the problem generically.
- 2. Ask yourself: Is this likely to be a common problem?

The first step is important because if we state our problem as "Allow client code to efficiently compute the average student grade in a linked list of records encapsulated in a class," it sounds like it's specific to our situation. If, however, we state the problem as "Allow client code to efficiently traverse a linked list without providing direct access to the list's pointers," then we begin to understand that this might be a common problem. Surely, we might ask ourselves, as often as programs store linked lists and other sequentially accessed structures within classes, other programmers must have figured out ways to allow efficient access to every item in the structure?

## Finding a Component

Now that we've agreed to look, it's time to find our component. To make things clear, let's restate the original programming problem as a research problem: "Find a component we can use to modify our studentCollection class to allow client code to efficiently traverse the internal list." How do we solve this problem? We could start by looking at any of our component types: patterns, algorithms, abstract data types, or libraries.

Suppose we started looking at the standard C++ libraries. We would not necessarily be looking for a class to "plug in" to our solution, but we instead could mine a library class that was similar to our studentCollection class for ideas. This employs the analogy strategy we used to solve programming problems. If we find a class that has an analogous problem, we can borrow its analogous solution. Our previous exposure to the C++ library has brought us into contact with its container classes, such as vector, and we should look for the container class that's most like our student collection class. If we go to a favorite C++ reference, be that a book or a site on the Web, and review the C++ container classes, we see there is a "sequence container" called List that fits the bill. Does the list class allow efficient traversal by client code? It does, using an object known as an iterator. We see that the list class provides methods begin and end that produce iterators, which are objects that can reference a particular item in the list and be incremented to make the iterator reference the next object in the list. If integerList is a list<int>, populated with integers, and iter is a list<int>::iterator, then we could display all of the integers in the list with the following:

```
iter = integerList.begin();
while (iter != integerList.end()) {
    cout << *iter << "\n";
    iter++;
}
```

Through the use of the iterator, the list class has solved the problem of providing a mechanism to the client for efficiently traversing the list. At this point, we might think to drop the list class itself into our studentCollection class, replacing our home-baked linked list. We could then create begin and end methods for our class that would wrap the same methods from the embedded list object, and the problem would be solved. This, however, runs straight into the issue of good versus bad reuse. Once we fully understand the iterator concept and can reproduce it on our own in our own code, plugging an existing class from the Standard Template Library into our code will be a good option—perhaps the best option. If we're not able to do that, using the List class becomes a shortcut that doesn't help us grow as programmers. Sometimes, of course, we must avail ourselves of components that we couldn't reproduce, but if we fall into the habit of depending on other programmers to solve our problems, we risk never becoming problem solvers ourselves. So let's implement the iterator ourselves. Before we do that, though, let's briefly look at other ways we could have arrived at the same place. We began the search in the standard template libraries, but we could have begun elsewhere. For example, we could have searched through a list of common design patterns. Under the heading of "behavioral patterns," we would find the iterator pattern, in which the client is allowed sequential access to a collection of items without exposing the underlying structure of the collection. This is exactly what we need, but we could have found it only by searching through a list of patterns or remembering it from previous investigations of patterns. We could have started our search with abstract data types because list in general, and linked list in particular, are common abstract data types. However, many discussions and implementations of the list abstract data type do not consider client list traversal to be a basic operation, so the iterator concept never comes up. Finally, if we begin our search in the algorithms area, we would be unlikely to find anything helpful. Algorithms tend to describe tricky code, and the code to create an iterator is fairly simple, as we will soon see. In this case, then, the class library was the quickest route to our destination, followed by patterns. As a general rule, however, you must consider all component types when searching for a helpful component.

## Applying the Component

We now know we're going to make an iterator for our studentCollection class, but all the list standard library class has shown us is how the iterator methods work externally. If we got stuck on implementation, we might consider reviewing the source code list and its ancestor classes, but given the difficulty of reading large swaths of unfamiliar code, that is a measure of last resort. Instead, let's just think our way through this. Using the previous code example as a guide, we can say that an iterator is defined by four central operations:

- 1. A method in the collection class that provides an iterator that references the first item in the collection. In the list class, this was begin.
- 2. A mechanism to test whether the iterator has advanced past the last item in the collection. In the previous example, this was a method called end in the list class that produced a special iterator object to test against.
- 3. A method in the iterator class that moves the iterator so that it references the next item in the collection. In the previous example, this was the overloaded ++ operator.
- 4. A method in the iterator class that returns the currently referenced item in the collection. In the previous example, this was the overloaded * (prefixed) operator.

In terms of writing the code, nothing here looks difficult. It's just a question of putting everything in the right place. So let's get started. From the descriptions above, our iterator, which we'll call sciterator, needs to store a reference to an item in the studentCollection and needs to be able to advance to the next item. Thus, our iterator should store a pointer to a studentNode. That will allow it to return the studentRecord contained within, as well as advance to the next studentNode. Therefore, the private section of iterator class will have this data member:

```
studentCollection::studentNode * current;
```

Right away, we've got a problem. The studentNode type is declared within a private section of studentCollection, and therefore the line above won't work. Our first thought is that perhaps studentNode shouldn't have been declared privately, but that's not the right answer. The node type is inherently private because we don't want random client code to depend upon a particular implementation of the node type; thus creating code that could break if we modify our class. Nevertheless, we need to allow sciterator access to our private type. We do that with a friend declaration. In the public section of studentCollection, we add:

```
friend class sciterator;
```
