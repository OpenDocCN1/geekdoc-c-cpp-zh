# How It Works

You create the double-ended queue container like this:

```
deque<Person^> people = gcnew deque<Person^>();
```

The type parameter to the deque<T> template is now Person, so you will be storing Person objects, not handles.

The storage for the element to be inserted into the container is now defined like this:

```
Person person; // Stores a Person
```

You are now going to store Person objects, so the working storage is no longer a handle, as it was in the previous example.

The input loop is the same as in the previous example except for the last two statements in the while loop:

```
person = Person(first->Trim(), second->Trim());
people->push_back(person);
```

You create a Person object using the same syntax as in native C++. Although you don't use the gcnew keyword here, the compiler will arrange for the object to be created on the CLR heap because ref class objects cannot be created on the stack.

After the input loop, you sort the elements in the container:

```
sort(people->begin(), people->end());
```

The sort() algorithm expects two iterators to specify the range of elements to be sorted, and you obtain these by calling the begin() and end() functions for the container.

Finally, you list the contents of the container in a for each loop:

```
for each(Person^ p in people)
Console::WriteLine(L"[0]", p);
```

Note that you still use a handle as the loop variable. Even though the container stores the objects themselves, you access them through a handle in a for each loop.

Of course, you could use the subscript operator for the container to access the objects. In this case, the output loop could be like this:

```
for(int i = 0 ; i<people->size() ; i++)
Console::WriteLine("^[0]", %people[i]);
```

The subscript operator returns a reference to an object in the container, and because the Console::WriteLine() function expects a handle, you have to use the % operator to obtain the address of the object.