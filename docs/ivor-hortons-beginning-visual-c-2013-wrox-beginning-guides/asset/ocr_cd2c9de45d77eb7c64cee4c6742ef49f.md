Finally, you empty the vector by calling its clear() function. This deletes everything stored in the container. There is no need to delete Person objects. This will be taken care of when the smart pointers are destroyed.

You could also store shared_ptr<Person> objects in the vector:

```
vector<shared_ptr<Person>> people; // Vector of Person object pointers
```

The statement to store the pointers in the vector would be:

```
people.push_back(make_shared<Person>(firstname, secondname));
```

The loop to output the Person objects would be the same. However, there's a difference between using unique_ptr and shared_ptr. This rather less efficient loop would work with shared_ptr objects:

```
for(auto p : people)
    p->showPerson();
```

However, this will not compile with unique_ptr objects in the vector because they cannot be copied. You must use a reference to access the elements in this case.

These statements also would not compile:

```
auto pPerson = make_unique<Person>(firstname, secondname);
people.push_back(pPerson);
```

This involves copying the unique_ptr object so it's not allowed.

You could do this though:

```
people.push_back(std::move(pPerson));
```

This moves the pointer in pPerson to a unique_ptr in the vector. But now pPerson is not valid, so this statement would throw an exception:

```
pPerson->showPerson();
```

If you plan to retain a smart pointer for use after you have stored it in a container, use a shared_ptr and not a unique_ptr.

# Array Containers

The array<T,N> template that is defined in the array header defines a container that is similar to an ordinary array in that it is of fixed length, N, and you can use the subscript operator to access the elements. You can also initialize an array container with an initializer list. For example:

```
std::array<double, 5> values {1.5, 2.5, 3.5, 4.5, 5.5};
```

If you supply fewer initializers than there are elements, the remaining elements will be initialized with the equivalent of zero. This means nullptr if the elements are pointers, and objects created by the default constructor if the elements are objects of a class type. If you supply too many initializers, the code won't compile.

You can define an array container without initializing it:

```
std::array<int, 4> data;
```