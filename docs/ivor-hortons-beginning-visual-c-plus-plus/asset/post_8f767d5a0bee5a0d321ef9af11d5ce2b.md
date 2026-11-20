
```
cout << endl;
cout << endl << "In descending sequence the values you entered are:" << endl;
sort(data.rbegin(), data.rend());
for(iter = data.begin(); iter != data.end(); iter++)
    cout << *iter << " ";
cout << endl;
// Calculate the sum of the elements
cout << endl << "The sum of the elements in the queue is: "
    << accumulate(data.begin(), data.end(), 0) << endl;

return 0;
}
```

Here is some sample output from this program:

Enter a series of non-zero integers separated by spaces. Enter 0 to end.
405 302 1 23 67 34 56 111 56 99 77 82 3 23 34 111 89 0

The values you entered are:
89 111 34 23 3 82 77 99 56 111 56 34 67 23 1 302 405

In reverse order the values you entered are:
405 302 1 23 67 34 56 111 56 99 77 82 3 23 34 111 89

In descending sequence the values you entered are:
405 302 111 111 99 89 82 77 67 56 56 34 34 23 23 3 1

The sum of the elements in the queue is: 1573

## How It Works

You create the double-ended queue container and two iterator variables at the beginning of main():

```
deque<int> data;
deque<int>::iterator iter; // Stores an iterator
deque<int>::reverse_iterator riter; // Stores a reverse iterator
```

The data container is empty to start with. You will be using the iter variable for storing an iterator that accesses the queue elements in a forward direction, and the riter variable for storing a reverse iterator. iter and riter are of different types, but they are both random access iterators in the case of a deque<> container. This means you can increment or decrement them, or add or subtract integer values. The iterator types are defined within the container class, so you always get the type of iterator that is suited to the organization of the container. For vector and double-ended queue containers, you get random access iterators.

The input is read in a while loop:

```
int value(0);
while(cin >> value, value != 0)
    data.push_front(value);
```

The while loop condition makes use of the comma operator to separate two expressions, one that reads an integer from cin into value and another that tests whether the value read is non-zero. You saw in Chapter 2 that the value of a series of expressions separated by commas is the value of the rightmost expression, so the while loop continues as long as the expression value != 0 is true, and the value read is non-zero. Within the loop you store the value in the queue using the push_front() function.

The next loop lists the values contained in the queue:

```
cout << endl << "The values you entered are: " << endl;
for (iter = data.begin(); iter != data.end(); iter++)
    cout << *iter << " ";
```

This uses iter as the loop control variable to output the values. The loop ends when iter is incremented to be equal to the iterator returned by the end() function. You could also write this as a while loop:

```
iter = data.begin();
while (iter != data.end())
    cout << *iter++ << " ";
```

Here iter is incremented within the loop after the value it points to has been written to cout.

The next loop outputs the values in reverse order:

```
for(riter = data.rbegin(); riter != data.rend(); riter++)
    cout << *riter << " ";
```

This uses a reverse iterator, so the loop starts with the last element and ends when riter is incremented to be equal to the iterator returned by rend(). The rbegin() function returns an iterator pointing to the last element and the rend() function returns an iterator pointing to one before the first element.

Next you sort the elements in descending sequence and output them:

```
sort(data.rbegin(), data.rend());
for(iter = data.begin(); iter != data.end(); iter++)
    cout << *iter << " ";
```

The default operation of the sort() algorithm is to sort the sequence, passed to it by the two random access iterator arguments, in ascending sequence. Here you pass reverse iterators to the functions, so it sees the elements in reverse order and sorts the reversed sequence in ascending order. The result is that the elements end up in descending sequence when seen in the normal forward order.

The last operation in main() is to output the sum of the elements:

```
cout << endl << "The sum of the elements in the queue is: "
    << accumulate(data.begin(), data.end(), 0) << endl;
```

You could use a conventional loop to do this, but here you make use of the accumulate() algorithm that is defined in the numeric header. This accumulates the sum of the sequence of elements identified by the first two arguments. The third argument specifies an initial value for the sum and must be the same type as the elements in the sequence. Supplying an initial value ensures that you always get a sensible result, even if the sequence to be summed is empty. The accumulate() function returns the result of the operation. You can apply the accumulate() function to a sequence of values of any numeric type.

## Using List Containers

The list<> container template that is defined in the list header implements a doubly-linked list. The big advantage a container has over a vector or a double-ended queue is that you can insert or delete elements anywhere in the sequence in constant time. The range of constructors for a list container is similar to that for a vector or double-ended queue. This statement creates an empty list:

```
list<string> names;
```

You can also create a list with a given number of default elements:

```
list<string> sayings(20); // A list of 20 empty strings
```

Here's how you create a list containing a given number of elements that are identical:

```
list<double> values(50, 2.71828);
```

This creates a list of 50 values of type double.

Of course, you can also construct a list initialized with values from a sequence specified by two iterators:

```
list<double> samples(++values.begin(), --values.end());
```

This creates a list from the contents of the values list, omitting the first and last elements in values. Note that the iterators returned by the begin() and end() functions for a list are bidirectional iterators, so you do not have the same flexibility as with a vector or a deque container that supports random access iterators. You can only change the value of a bidirectional iterator using the increment or decrement operator.

Just like the other sequence containers, you can discover the number of elements in a list by calling its size() member function. You can also change the number of elements in a list by calling its resize() function. If the argument to resize() is less than the number of elements in the list, elements will be deleted from the end; if the argument is greater, elements will be added using the default constructor for the type of elements stored.

## Adding Elements to a List

You add an element to the beginning or end of a list by calling push_front() or push_back(), just as you would for a double-ended queue. To add elements to the interior of a list, you use the insert() function, which comes in three versions. Using the first version, you can insert a new element at a position specified by an iterator:

```
list<int> data(20, 1); // List of 20 elements value 1
data.insert(++data.begin(), 77); // Insert 77 as the second element
```

The first argument to insert() is an iterator specified in the insertion position, and the second argument is the element to be inserted. The increment operator applied to the bidirectional iterator returned by begin() makes it point to the second element in the list. After executing this, the list contents will be:

```
1 77 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
```

You can see that the list now contains 21 elements, and that the elements from the insertion point on are simply displaced to the right.

You can also insert a number of copies of the same element at a given position:

```
list<int>::iterator iter = data.begin();
for(int i = 0; i < 9 ; i++)
    ++iter;
data.insert(iter, 3, 88); // Insert 3 copies of 88 starting at the 10th
```

The first argument to the insert() function is an iterator specifying the position, the second argument is the number of elements to be inserted, and the third argument is the element to be inserted repeatedly. To get to the tenth element you increment the iterator nine times in the for loop. Thus, this fragment inserts three copies of 88 into the list, starting at the tenth element. Now the contents of the list will be:

```
1 77 1 1 1 1 1 1 1 1 88 88 88 1 1 1 1 1 1 1 1 1
```

Now the list contains 24 elements.

Here's how you can insert a sequence of elements into a list:

```
vector<int> numbers(10, 5); // Vector of 10 elements with value 5
data.insert(--(data.end()), numbers.begin(), numbers.end());
```

The first argument to insert() is an iterator pointing to the second to last element position. The sequence to be inserted is specified by the second and third arguments to the insert() function, so this will insert all the elements from the vector into the list, starting at the second to last element position. After executing this, the contents of the list will be:

```
1 77 1 1 1 1 1 1 1 1 88 88 88 1 1 1 1 1 1 1 1 1 1 5 5 5 5 5 5 5 5 5 5 1
```

Inserting the 10 elements from numbers in the second-to-last element position displaces the last two elements in the list to the right. The list now contains 34 elements.

## Accessing Elements in a List

You can obtain a reference to the first or last element in a list by calling the front() or back() function for the list. To access elements interior to the list you must use an iterator, and increment or decrement the iterator, to get to the element you want. As you have seen, the begin() and end() functions return a bidirectional iterator pointing at the first element, or one past the last element, respectively. The rbegin() and rend() functions return bidirectional iterators and enable you to iterate through the elements in reverse sequence.

Let's try out some of what we have seen in an example.
