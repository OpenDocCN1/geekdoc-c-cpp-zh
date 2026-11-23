
words. The last line initializes the count to zero to indicate that the stack is empty.

The contents of the heap and stack now look like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_556_0.png)

The constructor then returns, leaving the object initialized as shown.

The next method call occurs during the first cycle of the for loop, when i is the value 0. This cycle generates a call to cstk.push with an argument equal to the character 'A'. Once again, push is a method call, so the frame will include the pointer variable this along with the parameter ch, as follows:

![](img/0b1a45d6f24e03accf8c3b950de16661_556_1.png)

Given that count is not equal to capacity, this call is straightforward. The character ch is copied to the dynamic array and the count is incremented, like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_556_2.png)

The next nine cycles of the `for` loop proceeded in the same way, filling up the available capacity in the stack:

![](img/0b1a45d6f24e03accf8c3b950de16661_557_0.png)

At this point, the next call to `cstk.push` creates a frame in which `count` is equal to `capacity`:

![](img/0b1a45d6f24e03accf8c3b950de16661_557_1.png)

This condition generates a call to the private method `expandCapacity`, which declares the local variables `oldArray` and `i`. These variables appear along with the pointer to the current object in the stack frame at the top of this diagram:

![](img/0b1a45d6f24e03accf8c3b950de16661_557_2.png)

The operation of expandCapacity is sufficiently interesting that it makes sense to go through the process in more detail. The lines

```
char *oldArray = array;
capacity *= 2;
char *array = new char[capacity];
```

copy the old array pointer and then allocate a new dynamic array with twice the original capacity:

![](img/0b1a45d6f24e03accf8c3b950de16661_558_0.png)

The for loop then copies the characters from the old array into the new one, leaving the following configuration:

![](img/0b1a45d6f24e03accf8c3b950de16661_558_1.png)

The last statement in the body of expandCapacity is

```
delete[] oldArray;
```

This statement frees the old array storage so that the memory looks like after `expandCapacity` returns:

![](img/0b1a45d6f24e03accf8c3b950de16661_559_0.png)

Now that there is room in the array, the `push` method can operate just as it did before. The state after `push` returns looks like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_559_1.png)

The main program then continues through the rest of the alphabet, doubling the capacity once more when the count hits 20.

The only other noteworthy event in this example occurs when the function `main` returns. At that point, the variable `cstk` goes out of scope, which triggers a call to the `~CharStack` destructor. The destructor ensures that the dynamic array storage allocated during the lifetime of the character stack is returned to the heap.

## 12.4 Copying objects

As it appears in Figures 12-4 and 12-5, the implementation of the `CharStack` class is not quite finished. As long as you pass every `CharStack` object by reference and never assign one `CharStack` value to another, everything will work just fine. If, however, your code ends up passing a `CharStack` by value or tries to make a copy of an existing `CharStack`, your program is likely to crash in some unpredictable way.

## The distinction between shallow and deep copying

The crux of the problem in the current implementation of the CharStack class is that C++ interprets assignment of one object to another in a way that often makes sense, but which usually fails miserably if that object contains any dynamically allocated memory. By default, C++ assigns one object to another by copying the value of each of its instance variables. If those values are the usual kinds of data values—numbers, characters, and the like—the copy operation does exactly what you want. If the value is a pointer, however, copying the pointer does not actually copy the underlying values. C++'s default behavior is called shallow copying because it doesn't extend beneath the surface. When you copy an object that contains dynamic memory, you usually want to copy the underlying data as well. That process is called deep copying.

To get more of a sense of the importance of this problem, think about what happens if you call the following code:

```
CharStack s1, s2;
s1.push('A');
s2 = s1;
```

What you want this program to do is initialize s2 to be a copy of s1, which means that both stacks would contain the character A at the top of an independent stack. That is exactly what would happen if C++ used deep copying to initialize s2. If you allow C++ to use its default technique of shallow copying, however, executing these statements will almost certainly cause problems at some point in the program.

The easiest way to see how this code works is to draw a heap-stack diagram showing the state of memory at the end of this sequence of statements. That diagram looks like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_560_0.png)

The shallow copy has copied the count and capacity fields correctly but leaves the array field in each structure pointing to the same dynamic array. If you were to pop the top character off stack s2 and then push some other character, that operation would change the contents of `s1` as well, which is not what you want if the stacks are supposed to be independent copies.

Worse still, the program is likely to crash when the function declaring the variables `s1` and `s2` returns. When that happens, both variables go out of scope, which in each case triggers a call to the `CharStack` destructor. The first destructor call will free the array, and the second one will try to do the same thing. Freeing the same memory twice is illegal, but there is no guarantee that C++ will detect and report the error. On some machines, the second call to `free` will compromise the internal structure of the heap, which will at some point cause the program to fail.

If you want to copy a `CharStack` so that the copy is independent of the original, you need to make a deep copy, which looks like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_561_0.png)

Writing the code to make a deep copy isn't hard. The interesting challenge is getting C++ to invoke that code when you assign one `CharStack` to another.

## Assignment and copy constructors

In C++, you can change the default shallow-copying behavior by redefining two methods. One of those methods is the assignment operator. The second is a special form of the constructor called the `copy constructor`, which initializes an object from an existing one. In C++, the assignment operator is called only when you assign a value to an object that already exists. Whenever an object is being initialized for the first time, C++ invokes the copy constructor.

By default, the assignment operator and the copy constructor create a shallow copy as described in the preceding section. If you want your classes to support deep copying, all you have to do is supply new definitions for these two methods that copy the data in the heap as well.

In C++, the definitions required to override the copy constructor and the assignment operator are full of details that are easy to get wrong if you try to write these definitions from scratch. In most cases, the best approach is to copy these methods from a pattern you know works and then make whatever changes are necessary to support your class. As an example, the definitions that must be added to the charstackpriv.h file to implement deep copying appear in Figure 12-7.

### FIGURE 12-7 Definitions necessary to support deep copying for the CharStack class

```
public:
/*
 * Copy constructor: CharStack
 *
 * Initializes the current object to be a deep copy of the argument.
 */
CharStack(const CharStack & cstk) {
    copyInternalData(cstk);
}

/* Operator: =
 *
 * Usage: s1 = s2;
 *
 * ----------------------------------------------------------
 * Assigns s2 to s1 so that the two stacks function as independent copies.
 * For the CharStack class, this kind of assignment requires making a
 * deep copy that includes the dynamic array.
 */
CharStack & operator=(const CharStack & rhs) {
    if (this != &rhs) {
        delete[] array;
        copyInternalData(rhs);
    }
    return *this;
}

private:

/* Private method: copyInternalData
 *
 * Copies all the data from the CharStack passed as an argument into
 * the current object, including the characters in the dynamic array.
 */
void copyInternalData(const CharStack & cstk) {
    array = new char[cstk.capacity];
    for (int i = 0; i < cstk.count; i++) {
        array[i] = cstk.array[i];
    }
    count = cstk.count;
    capacity = cstk.capacity;
}
```
