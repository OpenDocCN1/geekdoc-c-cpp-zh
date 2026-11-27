insert(iterator, value)
Inserts an element into the vector.
Example:
vector<int> v(10);
v.insert(v.begin(), 1); // inserts value 1 just before the element pointed to by the iterator.

insert(iterator, n, value)
Inserts n copies of value into the vector, starting just before the position pointed to by the iterator.
Example:
vector<int> v(10);
v.insert(v.begin(), 5, 1); // inserts value 1 just before the element pointed to by the iterator.

insert(iterator, first, last)
Inserts a range of elements [first, last) into the vector, starting just before the position pointed to by the iterator.
Example:
vector<int> v(10);
v.insert(v.begin(), v2.begin(), v2.end());

pop_back()
Removes the last element from the vector, thus reducing its size by one.
Example:
vector<int> v(10);
v.pop_back(); // removes the last element from the vector.

push_back(value)
Adds a new element at the end of the vector, thus increasing its size by one. If the vector is already filled to capacity, it is automatically resized.
Example:
vector<int> v(10);
v.push_back(1); // adds value 1 at the end of the vector.

reverse()
Reverses the order of the elements in the vector (the first element becomes the last element, and the last element becomes the first element).
Example:
vector<int> v(10);
reverse(v.begin(), v.end()); // reverses the order of elements in v.

resize(n)
Resizes a vector to have n elements. If n is greater than the vector's current size, the vector is extended... If n is less than the current size, the vector is reduced to its first n elements.
Example:
vector<int> v(10);
v.resize(5); // reduces the size of v to 5.

size()
Returns the number of elements in the vector.
Example:
vector<int> v(10);
int n = v.size(); // n is 10.

swap(vector&)
Swap the contents of the vector with the contents of vector.
Example:
vector<int> v1(10);
vector<int> v2(20);
v1.swap(v2); // swaps the contents of v1 and v2.

# Algorithm

The algorithms provided by the STL are implemented as function templates and perform various operations on elements of containers. ... Table 15-5 lists a few of them. (The table gives only general descriptions.)