The function object specified by the third argument must have a single parameter of the type stored in the container that the iterators will access. This will enable you to access the object in the container that is referred to by the current iterator. Iterations run from start_iterator to end_iterator-1.

Here's a code fragment that illustrates how this works:

```
std::array<string, 6> people = { "Mel Gibson", "John Wayne", "Charles Chaplin",
                                     "Clint Eastwood", "Jack Nicholson", "George Clooney"};
Concurrency::parallel_for_each(people.begin(), people.end(), [](string& person)
{
    size_t space(person.find(' '));
    std::string first(person.substr(0, space));
    std::string second(person.substr(space + 1, person.length() - space - 1));
    person = second + " " + first;
});
std::for_each(people.begin(), people.end(), [](std::string& person)
{
    std::cout << person << std::endl;
});
```

The parallel_for_each algorithm operates on the people array. Obviously, a real application would have more than 6 elements. The third argument specifies the function that does the work on each iteration. The parameter is a reference to type string because the elements in people are of type string. The function reverses the order of the names in each string. The last statement uses the STL for_each algorithm to list the contents of the people array. You can see that the PPL parallel_for_each algorithm has essentially the same syntax as the STL for_each algorithm.

Note that none of the parallel algorithms provide for premature termination of the operation. With a for loop, for example, you can use a break statement to terminate the loop, but this does not apply with the parallel algorithms. The only way to terminate the operation of a parallel algorithm before all concurrent operations have been completed is to throw an exception from within the function that defines the work to be done. This will stop all parallel operations immediately. Here's an example of how you can do that:

```
int findIndex(const std::array<string, 6>& people, const std::string& name)
{
    try
    {
        Concurrency::parallel_for(static_cast<size_t>(0), people.size(), [=](size_t n)
        {
            size_t space(people[n].find(' '));
            if(people[n].substr(0, space) == name)
                throw n;
        });
        catch(size_t index) { return index; }
        return -1;
    }
```

This function searches the array from the previous fragment to find a particular name string. The parallel_for compares the name, up to the first space in the current people array element, with the second argument to the findIndex() function. If it's a match, the lambda expression throws an exception that will be the current index to the people array. This will be caught in the catch clause in the findIndex() function, and the value that was thrown will be returned. Throwing the exception terminates all current activity with the parallel_for operation. The findIndex()