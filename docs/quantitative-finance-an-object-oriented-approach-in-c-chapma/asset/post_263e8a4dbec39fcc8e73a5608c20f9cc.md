
adding or subtracting integer values. Like pointers, iterators are inherently unsafe — there is no guarantee that they point to a valid element in a valid container. It is up to the user of the iterator to ensure that one doesn't iterate beyond the bounds of a container, or dereference an iterator that points to a container that no longer exists.

The other four categories of iterators are restrictions of the random access iterator. A bidirectional iterator supports only the dereferencing operator * and the increment and decrement operators ++ and --. A forward iterator restricts this further by not allowing decrementation --. Input and output iterators are forward iterators that respectively only permit reading from or writing to a sequence in one pass. The properties of an iterator supported by a particular container depend on the type of container.

The list template is defined in the header file <list>. This sequence container allows the user to rapidly insert or delete objects at any position, but random access is not supported. To illustrate some key functionality, consider the following example of a list of integers:3 First declare a list of integers with

```cpp
std::list<int> my_list;
```

This list is initially empty. The list member function push_back() appends elements to the back of the list. If i is an int, the list can be populated with integers from 1 to 10 by

```cpp
for(i=1;i<=10;i++) my_list.push_back(i);
```

To access elements in the list, declare a list iterator,

```cpp
std::list<int>::iterator my_iter;
```

Using this iterator, one could then proceed to print the elements of the list,

```cpp
for(my_iter=my_list.begin();
my_iter!=my_list.end();my_iter++)
std::cout << *my_iter << ' ' << std::flush;
```

where the member function begin() of list returns an iterator pointing to the first element of the list and end() returns an iterator that points one past the last item in the list. Note that the continuation condition in the for loop must be

```cpp
my_iter!=my_list.end();
```

rather than

```cpp
my_iter < my_list.end();
```

as the list iterator object does not support < comparison.

The member function insert() serves to insert an element in a list, i.e.

```cpp
my_list.insert(my_iter,j);
```

inserts j into the list after the element to which my_iter is currently pointing. Conversely,

3 For a more detailed documentation of the full functionality, see e.g. Lischner (2003). An example program containing the code discussed here can be found in the file ListExample.cpp on the website for this book.

```cpp
my_list.erase(my_iter); (2.14)
```

erases from the list the element to which `my_iter` is currently pointing.

The `vector` template is defined in the header file `<vector>`. This sequence container supports all operations supported by `list`, and also permits random access.4 Thus one could create a vector of integers 1 to 10 by

```cpp
std::vector<int> my_vector(10);
for(i=1;i<=10;i++) my_vector[i-1] = i; (2.15)
```

and print all the elements in a vector by

```cpp
for(i=0;i<my_vector.size();i++)
    std::cout << my_vector[i] << ' ' << std::flush; (2.16)
```

where the member function `size()` returns the number of elements in the vector. Note that assigning a value to an element in a vector at the random access operator `[]` as in (2.15) requires that an element already exists at that position, which is why the vector was constructed explicitly to a size of 10 (as opposed to using the default constructor, which would have resulted in a vector of length zero). Also, if a vector is resized, either explicitly by a call to the member function `resize()` or implicitly because an `insert()` operation requires it, the contents of the entire vector becomes invalid, so `resize()` and `insert()` operations on vectors should typically be avoided.

The `map` template is defined in the header file `<map>`. This associative container stores pairs of `keys` and `values`, where each key is assumed to be unique. Elements in the map can be accessed via their keys using the operator `[]`. If a key is accessed, which does not exist in a map, an element with that key is created. Thus one can create an empty map, say where the keys are strings and the values are doubles, by

```cpp
std::map<std::string,double> my_map; (2.17)
```

and proceed to fill the map with elements by assigning values to unique keys, as Listing 2.1 demonstrates.

A map organises its elements in ascending order, which by default is determined by comparing keys using the operator `<`.5 Thus the `for` loop at the end of Listing 2.1 will iterate over the elements in alphabetical order of the keys. (This is how the operator `<` is overloaded for `std::string` in the Standard Template Library.) Dereferencing the map iterator returns a `std::pair` of a key and the corresponding value, accessed respectively by the member functions `first()` and `second()` of `pair`.

4 An example program can be found in the file VectorExample.cpp on the website.

5 This behaviour can be modified (for details see e.g. Lischner (2003)), but this is beyond the scope of the present discussion.

## 2.1.5 The <algorithm> header

This header file defines a variety of generic algorithm function templates, in particular those that operate on iterators, but also standard operations such as the minimum or maximum of two values, respectively declared as

```cpp
template <typename T>
const T& max(const T& a, const T& b);
```

Similarly, to swap the values of two variables of the same type, use the template

```cpp
template <typename T>
void swap(T& a,T& b);
```

As an example of an algorithm that operates on iterators, suppose one wishes to apply a function f to each element in a given range within a container, given by input iterators pointing to the first and one past the last element in a range. One can use the

```cpp
template <typename Iter, typename Func> Func
for_each(Iter first, Iter last, Func f);
```

Note that the function object (functor) is passed into for_each and returned by value, so it must have a valid copy constructor. As an example, the class template in Listing 2.2 implements a functor, which when applied to each element in a range counts the number of occurrences of each value in that collection of elements. The typedef operator std::map<T,int>::iterator is overloaded to allow access to the map containing the result: once the count is completed. Listing 2.3 shows how the functor is applied to a list of integers using the for_each() template function.6

6 For the full, working source code see for_eachExample.cpp on the website.

```cpp
template <typename T>
class number_of_occurrences {
private:
    std::map<T,int> count_occurrences;
public:
    inline void operator()(const T &x) {
        count_occurrences[x]++;
    }
    inline operator std::map<T,int>&() {
        return count_occurrences;
    }
};
```

Listing 2.2: Functor for counting occurrences of a value in a collection of elements

```cpp
int main(int argc,char *argv[])
{
    int i;
    // Declare list.
    std::list<int> my_list;
    // Fill with integers 1 to 10.
    for (int i=1;i<10;i++) my_list.push_back(i);
    // Append another 5 and another 3
    my_list.push_back(5);
    my_list.push_back(3);
    // instantiate counting functor
    number_of_occurrences<int> f;
    // count occurrences of each integer using the for_each
    // algorithm template
    number_of_occurrences<int> g =
        for_each(my_list.begin(),my_list.end(),f);
    // Print number of occurrences of each integer
    std::map<int,int>::iterator my_itr;
    for (my_itr=occurrences.begin(); my_itr!=occurrences.end();my_itr++)
        std::cout << "The integer " << my_itr->first
        << " occurs " << my_itr->second
        << " times in the list. " << std::endl;
}
```

Listing 2.3: Counting occurrences of a value in a collection of elements using for_each()

Some of the code discussed in this and subsequent chapters also makes use of the sort function template, e.g.

```cpp
template <typename RandIter>
void sort(RandIter first,RandIter last);   (2.21)
