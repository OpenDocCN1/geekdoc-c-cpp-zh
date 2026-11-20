
contents will have been moved to the list. After executing these statements, strings will contain the elements:
third fourth first second

## Accessing Elements in a List

You can obtain a reference to the first or last element in a list by calling its front() or back() member. To access elements that are interior to the list you must use an iterator and increment or decrement it to get to the element you want. As you have seen, begin() and end() return a bidirectional iterator pointing at the first element, or one past the last element, respectively. The rbegin() and rend() functions return bidirectional iterators and enable you to iterate through the elements in reverse sequence. You can use the range-based for loop with a list so you don't have to use iterators when you want to process all the elements:

```cpp
std::list<std::string> strings;
strings.emplace_back("first");
strings.emplace_back("first");
std::string second("second");
strings.emplace_back(std::move(second));
strings.emplace_back("third");
strings.emplace_back("fourth");
for (const auto& s : strings)
    std::cout << s << std::endl;
```

The loop variable, s, is a reference that will reference each list element in turn.

## Sorting List Elements

Because a list<> container does not provide random access iterators, you cannot use the sort() function that is defined in the algorithm header. This is why the list<> template defines its own sort() member function. It comes in two versions. To sort a list in ascending sequence call the sort() member with no arguments. Alternatively, you can specify a function object or a lambda expression that defines a different predicate. For example:

```cpp
strings.sort (std::greater<std::string>()); // Descending sequence
```

You can also use the transparent version of the predicate:

```cpp
strings.sort(std::greater<>()); // Perfect forwarding
```

This will be faster because the arguments to the comparison operation will be moved, not copied. Let's try out some of what we have seen in an example.

## TRY IT OUT Working with a List

In this example you read sentences from the keyboard and store them in a list:

```cpp
// Ex0_06.cpp
// Working with a list
#include <iostream>
#include <list>
#include <string>
#include <functional>

using std::string;

void listAll(const std::list<string>& strings)
{
    for (auto& s : strings)
        std::cout << s << std::endl;
}

int main()
{
    std::list<string> text;

    // Read the data
    std::cout << "Enter a few lines of text. Just press Enter to end." << std::endl;
    string sentence;
    while (getline(std::cin, sentence, '\n'), !sentence.empty())
        text.push_front(sentence);

    std::cout << "Your text in reverse order: " << std::endl;
    listAll(text);

    text.sort();    // Sort the data in ascending sequence
    std::cout << "Your text in ascending sequence." << std::endl;
    listAll(text);

    text.sort(std::greater<>());    // Sort the data in descending sequence
    std::cout << "Your text in descending sequence." << std::endl;
    listAll(text);
}
```

### Here is some sample output:

Enter a few lines of text. Just press Enter to end:
This sentence contains three errors.
This sentence is false.
People who live in glass houses might as well answer the door.
If all else fails, read the instructions.
Home is where the mortgage is.

Your text in reverse order:
Home is where the mortgage is.
If all else fails, read the instructions.
People who live in glass houses might as well answer the door.
This sentence is false.
This sentence contains three errors.

Your text in ascending sequence:
Home is where the mortgage is.
If all else fails, read the instructions.
People who live in glass houses might as well answer the door.
This sentence contains three errors.
This sentence is false.

Your text in descending sequence:
This sentence is false.
This sentence contains three errors.
People who live in glass houses might as well answer the door.
If all else fails, read the instructions.
Home is where the mortgage is.

## How It Works

There's a helper function, `listAll()`, that outputs the contents of the `list<string>` container that is passed to it. The parameter is a reference so the container won't be copied. You output the contents of a list in a loop (in the `listAll()`) function like this:

```cpp
for (auto s : strings)
    std::cout << s << std::endl;
```

This lists each element from the list on a separate line.
You create a list container in `main()` to hold strings:

```cpp
std::list<string> text;
```

You then read an arbitrary number of input lines from the standard input stream:

```cpp
string sentence;
while(getline(std::cin, sentence, '\n'), !sentence.empty())
    text.push_front(sentence);
```

This uses the same idiom for input as the previous example. The second expression in the `while` loop condition determines when the loop ends, which will be when calling `empty()` for `sentence` returns true. You add each input to the list using the `push_front()` function, but you could equally use `push_back()`. The only difference would be that the order of elements in the list would be reversed.
A better way to code this would be to use an `emplace` function:

```cpp
while(getline(std::cin, sentence, '\n'), !sentence.empty())
    text.emplace_front(std::move(sentence));
```

This would move the string from the sentence to the front of the list. This would avoid any copying and therefore would be faster to execute. The `sentence` object would be empty after each `emplace_front()` operation.
You output the contents of the list by calling the `listAll()` function. The output presents the input in reverse order because using `push_front()` creates the list in reverse sequence. If you used `push_back()`, elements would be in the sequence they were entered.
Next, you sort the contents of the list and output it:

```cpp
text.sort(); // Sort the data in ascending sequence
std::cout << "\nYour text in ascending sequence: " << std::endl;
listAll(text);
```

This uses the `sort()` member of the `list<string>` object with no argument to sort the contents in ascending sequence. You sort the elements in descending sequence, like this:

```cpp
text.sort(std::greater<>()); // Sort the data in descending sequence
```

This uses the transparent version of the functor to get perfect forwarding.

## Other Operations on Lists

The `clear()` function deletes all the elements from a list. The `erase()` function allows you to delete either a single element specified by a single iterator, or a sequence of elements specified by a pair of iterators in the usual fashion — the first in the sequence and one past the last:

```cpp
std::list<int> numbers {10, 22, 4, 56, 89, 77, 13, 9};
numbers.erase(++begin(numbers)); // Remove the second element

// Remove all except the first and the last two
numbers.erase(++begin(numbers), --(--end(numbers)));
```

Initially, the list contains all the values in the initializer list. The first erase() operation deletes the second element, so the list will contain:

```
10 4 56 89 77 13 9
```

For the second erase() operation, the first argument is the iterator returned by begin(), incremented by 1, so it points to the second element. The second argument is the iterator returned by end(), decremented twice, so it points to the second-to-last element. Of course, this is one past the end of the sequence, so the element that this iterator points to is not included in the set to be deleted. The list contents after this operation will be:

```
10 13 9
```

The remove() function removes elements from a list that match a particular value. With the numbers list defined as in the previous fragment, you could remove all elements equal to 22 with the following statement:

```cpp
numbers.remove(22);
```

The assign() function removes all the elements from a list and copies either a single object into the list a given number of times, or copies a sequence of objects specified by two iterators. Here's an example:

```cpp
std::list<int> numbers {10, 22, 4, 56, 89, 77, 13, 9};
numbers.assign(10, 99); // Replace contents by 10 copies of 99
numbers.assign(data1, data1+4); // Replace contents by 22 4 56
```

The assign() function comes in the two overloaded versions illustrated here. The arguments to the first are the count of the number of replacement elements, and the replacement element value. The arguments to the second version are either two iterators or two pointers, specifying a sequence in the way you have already seen.

The unique() function will eliminate adjacent duplicate elements from a list, so if you sort the contents first, applying the function ensures that all elements are unique. Here's an example:

```cpp
std::list<int> numbers {10, 22, 4, 10, 89, 22, 89, 10}; // 10 22 4 10 89 22 89 10
numbers.sort(); // 4 10 10 10 22 22 89 89
numbers.unique(); // 4 10 22 89
```

The result of each operation is shown in the comments.

The splice() function removes all or part of one list and inserts it in another. Obviously, both lists must store elements of the same type. Here's the simplest way you could use the splice() function:

```cpp
std::list<int> numbers {1, 2, 3}; // 1 2 3
std::list<int> values {5, 6, 7, 8}; // 5 6 7 8
numbers.splice(++begin(numbers), values); // 1 5 6 7 8 2 3
```

The first argument to splice() is an iterator specifying where the elements should be inserted, and the second argument is the list that is the source of the elements. This operation removes all the elements from the values list and inserts them immediately preceding the second element in the numbers list.
