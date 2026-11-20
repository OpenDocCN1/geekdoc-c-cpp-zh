The last step is to output the contents of the vector:

```
std::cout << std::endl;
auto iter = cbegin(people);
while (iter != cend(people))
{
    iter->showPerson();
    ++iter;
}
```

Here, you use an iterator of type vector<Person>::const_iterator to output the elements with the type deduced automatically from the initial value. Within the body of the loop, you output the element that the iterator points to and then increment the iterator. The loop continues as long as iter is not equal to the iterator returned by cend().

This demonstrated the use of iterators but a range-based for loop would greatly simplify the code for the output:

```
for(const auto& p : people)
    p.showPerson();
```

The loop variable, p, will be of type Person&, which is a reference to the type of element stored in the vector.

# Sorting Vector Elements

The sort<T>() function template that is defined in the algorithm header will sort a sequence of objects of any type as long as the required comparisons are supported. Objects are sorted in ascending sequence by default so the < operation must be supported. You identify the sequence by two random access iterators that point to the first and one-past-the-last objects. Note that random access iterators are essential; iterators with lesser capability will not suffice. The type parameter, T, specifies the type of random access iterator that the function will use. Thus, the sort<T>() template can sort the contents of any container that provides random access iterators, as long as the object type supports comparisons.

In the previous example, you implemented operator <() in the Person class, so you could sort a sequence of Person objects. Here's how you could sort the contents of the vector<Person> container:

```
std::sort(std::begin(people), std::end(people));
```

This sorts the contents of the vector in ascending sequence. You can add an #include directive for algorithm, and put the statement in main() before the output loop, to see the sort in action. Note that you can use sort<T>() to sort arrays. The only requirement is that the < operator should work with the type of the elements. Here's a code fragment showing how you could use it to sort an array of integers:

```
const size_t N (100);
int data[N];
std::cout << "Enter up to " << N << " non-zero integers. Enter 0 to end\n";
int value {};
size_t count {};
for(size_t i {} ; i<N ; i++)    // Read up to N integers
```