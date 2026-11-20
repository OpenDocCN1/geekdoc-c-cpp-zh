
## Arrays vs linked lists

The primary advantage of a linked list over an array is that linked lists can be easily resized or added to, and that doing so doesn't require moving every element. For example, it's easy to add a new node into a linked list.

What if you want to keep your list sorted, and you need to add a new element to it. If your list is 1, 2, 5, 9, 10 and you want to insert the element 6, it needs to go between 5 and 9. With an array, you need to resize the array to fit the new element in, and then you have to move every single element from 9 to the end of the list. If your list had a thousand elements after the 10, you'd have to move every single one of them over one slot in the list. In other words, the performance of inserting into the middle of an array is proportional to the length of the array. With a linked list, you can just modify element 5 to point to your new element, and modify your new element to point to element 9, and you're done! The operation takes the same amount of time no matter how big your list is.

The primary advantage of an array over a linked list is that an array lets you choose any element very quickly, just by providing its index. A linked list, on the other hand, requires that you look through every element in the list until you find the one you want. This means that to get any advantage out of the array, the index needs to be meaningfully related to the value stored in the collection of items—otherwise, you'll have to go through the collection to find what you want anyway.

For example, you could use an array to create a vote tally where voters use numbers from 0-9 to express a preference for candidates who are assigned numbers 0 to 9; then the array index corresponds to a candidate, and the value of the array at that location is the number of votes for the candidate. There's no inherent relationship between candidates and these numbers, but we can make one simply by assigning each candidate a number. Then we can use that number to get information about that candidate.

Here's a simple implementation to show you what this looks like with an array:

```
#include <iostream>

using namespace std;

int main ()
{
    int votes[ 10 ];

    // make sure the election isn't rigged (by clearing out the array)
    for ( int i = 0; i < 10; ++i )
        votes[ i ] = 0;

    int candidate;
    cout << "Vote for the candidate of your choice, using numbers: 0) Joe 1) Bob 2) Mary 3) Suzy 4) Margaret 5) Eleanor 6) Alex 7) Thomas 8) Andrew 9) Ilene" << '\n';
    cin >> candidate;

    // enter votes until the user exits by entering a non-candidate number
    while ( 0 <= candidate && candidate <= 9 )
    {
        // notice that we can't use a do-while loop because we need to
        // check that the candidate is in the right range before
        // updating the array. A do-while loop would require reading in
        // the candidate value, then checking it, then incrementing the
        // vote.
        votes[ candidate ]++;
        cout << "Please enter another vote: ";
        cin >> candidate;
    }
    // display the votes
    for ( int i = 0; i < 10; ++i )
    {
        cout << votes[ i ] << '\n';
    }
}
```

Sample Code 39: vote.cpp

Notice how easy it is to update the count for a particular candidate.

We could get fancier and hold an array of structures, with each structure containing the vote count and the names of the candidates. This approach would make it easy to print out the names along with the votes.

Imagine what would happen if you tried to do the same thing with a linked list. The code would have to go element-by-element until it reached the selected candidate. A vote for candidate 5 would require the loop to go from the node for candidate 0 to the node for candidate 1 to the node for candidate 2 -- there's no way to jump into the middle of a linked list.

The time that it takes to access an element of the array by its index is **constant**, meaning it doesn't change with the size of the array. The time it takes to find an element in a linked list, on the other hand, is proportional to the size of the list, index or no index. As your list grows in size, this will become slower and slower.

If you were going to do this using a linked list, therefore, it would make no sense to assign numbers to candidates; instead, you might as well look for the candidates by name. (Comparing names will be slower than comparing indices, but if you're already choosing to use a linked list, you probably aren't worried about making the code maximally efficient.)

## How much space is required for a linked list?

The amount of space used by a data structure is an important consideration if the number of elements will be very large. For small data structures, you won't see a difference; for enormous data structures, taking up twice the amount of space may be a big deal.

Arrays generally take up less space per element. A linked list requires both the item in the list and a pointer to the next element of the list. This means a linked list starts out requiring about twice as much space per item in the list. However, linked lists can sometimes take up less space if you don't know beforehand how many elements will be stored. Instead of allocating a large array and then leaving much of that array empty, you can allocate new linked list nodes only when you need them, so you have never allocated extra memory that you won't use. (To avoid this problem, you could allocate the array dynamically, but this would require you to copy the elements of the array each time you allocated more memory, negating some of the size benefits.33)

## Other considerations

Arrays can also be multidimensional—for example, representing a chess board with an 8 by 8 array is easy whereas doing this with a linked list would require having a list composed of other lists, and accessing a particular element is going to be much slower and more difficult to understand.

## General rules of thumb

Here are a couple of rules of thumb for when you should use a linked list, and when you should use an array:

- Use arrays when you need constant time access to elements by index, and you know how many items you need to store in advance or when you need to minimize the space used per element.

- Use linked lists when you need to be able to continually add new elements,34 or you need to do a lot of insertions into the middle of your list.

In other words, linked lists and arrays serve complimentary purposes, and when you would use one or the other will depend on what you are trying to do.

## Quiz yourself

- 1. What is an advantage of a linked list over an array?
  - A. Linked lists take up less space per element
  - B. Linked lists can grow dynamically to hold individual new elements without copying existing elements
  - C. Linked lists are faster at finding a particular element than an array
  - D. Linked lists can hold structures as elements

- 2. Which of the following statements is true?
  - A. There is no reason to ever use an array
  - B. Linked lists and arrays have the same performance characteristics
  - C. Linked lists and arrays both allow constant time access to elements by index
  - D. It is faster to add an element into the middle of a linked list than to the middle of an array

- 3. When would you normally use a linked list?
  - A. When you only need to store one item
  - B. When the number of items you need to store is known at compile time
  - C. When you need to dynamically add and remove items
  - D. When you need instant access to any item in a sorted list without having to do any iteration to access it

- 4. Why is it OK to declare a linked list with a reference to the type of the list item? (struct Node {
  Node* p_next; })

33 You might choose to take this approach anyway, particularly if you wanted to have constant-time access using the array index. With data structures, there's usually no universally correct answer when you're comparing not-obviously-bad solutions.
34 The vector class from the standard template library (STL) actually makes it quite easy to add new elements to an array-like data structure, removing this advantage of linked lists. As a result, the vector class is typically a better choice than either a linked list or an array. We will talk about vectors shortly.
