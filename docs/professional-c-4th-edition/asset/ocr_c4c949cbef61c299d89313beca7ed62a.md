anymore, unless you first bring it back to a determinate state, for example by calling clear() on it!

You can also call push_back() as follows:

```
vec.push_back(string(5, 'a'));

```

The preceding call to push_back() triggers a call to the move version because the call to the string constructor results in a temporary object. The push_back() method moves this temporary string object into the vector, avoiding any copying.

# Emplace Operations

C++ supports emplace operations on most Standard Library containers, including vector. Emplace means “to put into place.” An example is emplace_back() on a vector object, which does not copy or move anything. Instead, it makes space in the container and constructs the object in place, as in this example:

```
vec.emplace_back(5, 'a');

```

The emplace methods take a variable number of arguments as a variadic template. Variadic templates are discussed in Chapter 22, but those details are not required to understand how to use emplace_back(). The difference in performance between emplace_back() and push_back() using move semantics depends on how your specific compiler implements these operations. In most situations, you can pick the one based on the syntax that you prefer.

```
vec.push_back(string(5, 'a'));
// Or
vec.emplace_back(5, 'a');

```

Since C++17, the emplace_back() method returns a reference to the inserted element. Before C++17, the return type of emplace_back() was void.

There is also an emplace() method that constructs an object in place at a specific position in the vector, and returns an iterator to the inserted element.

# Algorithmic Complexity and Iterator Invalidation

Inserting or erasing elements in a vector causes all subsequent elements to shift up or down to make room for, or fill in the holes left by, the affected elements. Thus, these operations take linear complexity. Furthermore, all iterators referring to the insertion or removal point or subsequent positions are invalid following the action. The iterators are not “magically” moved to keep up with elements that are shifted up or down in the vector—that’s up to you.

Also keep in mind that an internal vector reallocation can cause invalidation of all iterators referring to elements in the vector, not just those referring to elements past the point of insertion or deletion. See the next section for details.

# The Vector Memory Allocation Scheme

A vector allocates memory automatically to store the elements that you insert. Recall that the vector requirements dictate that the elements must be in contiguous memory, like in standard C-style arrays. Because it’s impossible to request add memory to the end of a current chunk of memory, every time a vector allocates more memory, it must allocate a new, larger chunk in a separate memory location and copy/move all the elements to the new chunk. This process is