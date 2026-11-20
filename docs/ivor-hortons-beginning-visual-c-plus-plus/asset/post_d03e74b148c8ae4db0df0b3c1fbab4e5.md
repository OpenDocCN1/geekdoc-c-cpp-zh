
```cpp
if(oldc < newc)
{
    oldc = newc;
    listInfo(numbers);
}
```

This loop calls the push_back() function for the numbers vector, to add 1000 elements. We are only interested in seeing output when the capacity increases, so the if condition ensures that we only display the capacity and size when the capacity increases.

The output shows an interesting pattern in the way additional space is allocated in the container. As you would expect with the initial size and capacity at 10, the first capacity increase occurs when you add the 11th element. The increase in this case is half the capacity, so the capacity increases to 15. The next capacity increase is when the size reaches 15, and the increase is to 22, so the increment is again half the capacity. This process continues with each capacity increase being half the current capacity. Thus, you automatically get larger chunks of memory space allocated when required, the more elements the vector contains. On the one hand, this mechanism ensures that once the initial memory allocation in a container is occupied, you don't cause more memory to be allocated every time you add a new element. On the other hand, this also implies that you should take care when reserving space for a large number of elements in a vector. If you set up a container that provides initially for 100,000 elements for example, exceeding this by one element will cause space for another 50,000 to be allocated. In this sort of situation you could check for reaching the capacity, and use reserve() to increase the available memory by a more appropriate and less extravagant amount.

## Accessing the Elements in a Vector

You have already seen that you can access the elements in a vector by using the subscript operator, just as you would for an array. You can also use the at() function where the argument is the index position of the element you want to access. Here's how you could list the contents of the numbers vector of integer elements in the previous example:

```
for(auto i = 0; i<numbers.size(); i++)
    cout << " " << numbers.at(i);
```

So how does the at() function differ from using the subscript operator, []? Well, if you use a subscript with the subscript operator that is outside the valid range, the result is undefined. If you do the same with the at() function, an exception of type out_of_range will be thrown. If there's the potential for subscript values outside the legal range to arise in a program, it's generally better to use the at() function and catch the exception than to allow the possibility of undefined results.

To access the first or last element in a vector container you can call the front() or back() function respectively:

```
cout << "The value of the first element is: " << numbers.front() << endl;
cout << "The value of the last element is: " << numbers.back() << endl;
```

Both functions come in two versions; one returns a reference to the object stored, and the other returns a const reference to the object stored. The latter option enables you to explicitly prevent modification of the object:

```
const int &firstvalue = numbers.front(); // firstvalue cannot be changed
int &lastvalue = numbers.back(); // lastvalue can be changed
```

Storing the reference that is returned in a const variable automatically selects the version of the function that returns a const reference.

## Inserting and Deleting Elements in a Vector

In addition to the push_back() function you have seen, a vector container supports the pop_back() operation that deletes the last element. Both operations execute in constant time, that is, the time to execute will be the same, regardless of the number of elements in the vector. The pop_back() function is very simple to use:

```
vec.pop_back();
```

This statement removes the last element from the vector vec and reduces the size by 1. If the vector contains no elements, then calling pop_back() has no effect.

You could remove all the elements in a vector by calling the pop_back() function repeatedly, but the clear() function does this much more simply:

```
vec.clear();
```

This statement removes all the elements from vec, so the size will be zero. Of course, the capacity will be left unchanged.

You can call the insert() function to insert one or more new elements anywhere in a vector, but this operation will execute in linear time, which means that the time will increase in proportion to the number of elements in the container. This is because inserting new elements involves moving the existing elements. The simplest version of the insert() function inserts a single new element at a specific position in the vector, where the first argument is an iterator specifying the position where the element is to be inserted, and the second argument is the element to be inserted. For example:

```
vector<int> vec(5, 99);
vec.insert(vec.begin()+1, 88);
```

The first statement creates a vector with five integer elements, all initialized to 99. The second statement inserts 88 after the first element; so, after executing this, the vector will contain:

99 88 99 99 99 99

You can also insert several identical elements, starting from a given position:

```
vec.insert(vec.begin()+2, 3, 77);
```

The first argument is an iterator specifying the position where the first element is to be inserted, the second argument is the number of elements to be inserted, and the third argument is the element to be inserted. After executing this statement, vec will contain:

```
99 88 77 77 77 99 99 99 99
```

You have yet another version of the insert() function that inserts a sequence of elements at a given position. The first argument is an iterator pointing to the position where the first element is to be inserted. The second and third arguments are input iterators specifying the range of elements to be inserted from some source. Here's an example:

```
vector<int> newvec(5, 22);
newvec.insert(newvec.begin()+1, vec.begin()+1, vec.begin()+5);
```

The first statement creates a vector with five integer elements initialized to 22. The second statement inserts four elements from vec, starting with the second. After executing these statements, newvec will contain:

```
22 88 77 77 77 22 22 22 22
```

Don't forget that the second iterator in the interval specifies the position that is one past the last element, so the element it points to is not included.

The erase() function can delete one or more elements from any position within a vector, but this also is a linear time function and will typically be slow. Here's how you erase a single element at a given position:

```
newvec.erase(newvec.end()-2);
```

The argument is an iterator that points to the element to be erased, so this statement removes the second to last element from newvec.

To delete several elements, you supply two iterator arguments specifying the interval. For example:

```
newvec.erase(newvec.begin()+1, newvec.begin()+4);
```

This will delete the second, third, and fourth elements from newvec. The element that the second iterator argument points to is not included in the operation.

As I said, both the erase() and insert() operations are slow, so you should use them sparingly when working with a vector. If you find you need to use them often in your application, a list<T> is likely to be a better choice of container.

The swap() function enables you to swap the contents of two vectors, provided, of course, the elements in the two vectors are of the same type. Here's a code fragment showing an example of how this works:

```
vector<int> first(5, 77); // Contains 77 77 77 77 77
vector<int> second(8, -1); // Contains -1 -1 -1 -1 -1 -1 -1 -1
first.swap(second);
```

After executing the last statement, the contents of the vectors first and second will have interchanged. Note that the capacities of the vectors are swapped as well as the contents, and, of course, the size.

The assign() function enables you to replace the entire contents of a vector with another sequence, or to replace the contents with a given number of instances of an object. Here's how you could replace the contents of one vector with a sequence from another:

```
vector<double> values;
for(int i = 1 ; i <= 50 ; i++)
  values.push_back(2.5*i);
vector<double> newdata(5, 3.5);
newdata.assign(values.begin()+1, values.end()-1);
```

This code fragment creates the values vector and stores 50 elements that have the values 2.5, 5.0, 7.5,... 125.0. The newdata vector is created with five elements, each having the value 3.5. The last statement calls the assign() function for newdata, which deletes all elements from newdata, and then inserts copies of all the elements from values, except for the first and the last. You specify the new sequence to be inserted by two iterators, the first pointing to the first element to be inserted and the second pointing to one past the last element to be inserted. Because you specify the new elements to be inserted by two iterators, the source of the data can be from any sequence, not just a vector. The assign() function will also work with regular pointers, so you could also insert elements from an array of double elements.

Here's how you use the assign() function to replace the contents of a vector with a sequence of instances of the same element:

```
newdata.assign(30, 99.5);
```

The first argument is the count of elements in the replacement sequence, and the second argument is the element to be used. This statement will cause the contents of newdata to be deleted and replaced by 30 elements, each having the value 99.5.

## Storing Class Objects in a Vector

So far, you have only seen vectors storing numerical values. You can store objects of any class type in a vector, but the class must meet certain minimum criteria. Here's a minimum specification for a given class T to be compatible with a vector, or, in fact, any sequence container:

```
class T
{
  public:
    T(); // Default constructor
    T(const T& t); // Copy constructor
    ~T(); // Destructor
    T& operator=(const T& t); // Assignment operator
};
```

Of course, the compiler will supply default versions of these class members if you don't supply them, so it's not difficult for a class to meet these requirements. The important thing to note is that they
