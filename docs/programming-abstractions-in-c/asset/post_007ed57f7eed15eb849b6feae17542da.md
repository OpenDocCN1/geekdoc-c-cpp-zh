
In C++, that is precisely what you do. That declaration introduces a new variable named vec, which is—as the template marker in angle brackets indicates—a vector of integers.

## Vector operations

When you declare a Vector variable, it starts out as an empty vector, which means that it contains no elements. Since an empty vector is not particularly useful, one of the first things you need to learn is how to add new elements to a Vector object. The usual approach is to invoke the add method, which adds a new element at the end of the Vector. For example, if vec is an empty vector of integers as declared in the preceding section, executing the code

```
vec.add(10);
vec.add(20);
vec.add(40);
```

changes vec into a three-element vector containing the values 10, 20, and 40. As with the characters in a string, C++ numbers the elements of a vector starting with 0, which means that you could diagram the contents of vec like this:

| vec | 10 | 20 | 40 |
|---|---|---|---|
| | 0 | 1 | 2 |

Unlike the more primitive array type that will be introduced in Chapter 11, the size of a vector is not fixed, which means that you can add additional elements at any time. Later in the program, for example, you could call

```
vec.add(50);
```

which would add the value 50 to the end of the vector, like this:

| vec | 10 | 20 | 40 | 50 |
|---|---|---|---|---|
| | 0 | 1 | 2 | 3 |

The insertAt method allows you to add new elements in the middle of a vector. The first argument to insertAt is an index number, and the new element is inserted before that position. For example, calling

```
vec.insertAt(2, 30);
```

inserts the value 30 before index position 2, as follows:

![](img/0b1a45d6f24e03accf8c3b950de16661_211_0.png)

Internally, the implementation of the Vector class has to expand the array storage and move the values 40 and 50 over one position to make room for the 30. From your perspective as a client, the implementation simply takes care of such details, and you don’t need to understand how it does so.

The Vector class also lets you remove elements. For example, calling

```
vec.removeAt(0);
```

removes the element from position 0, leaving the following values:

![](img/0b1a45d6f24e03accf8c3b950de16661_211_1.png)

Once again, the implementation takes care of shifting elements to close the gap left by the deleted value.

The Vector class includes two methods for selecting and modifying individual elements. The get method takes an index number and returns the value in that index position. For example, given the value of vec shown in the most recent diagram, calling vec.get(2) would return the value 40.

Symmetrically, you can use the set method to change the value of an existing element. For example, calling

```
vec.set(3, 70);
```

changes the value in index position 3 from 50 to 70, like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_211_2.png)

The get, set, insertAt, and removeAt methods all check to make sure that the index value you supply is valid for the vector. For example, if you were to call vec.get(4) in this vector, the get method would call error to report that the index value 4 is too large for a vector in which the index values run from 0 to 3. For get, set, and removeAt, the Vector implementation checks that the index is greater than or equal to 0 and less than the number of elements. The insertAt method allows the index to be equal to the number of elements, in which case the new value is added at the end of the array, just as it is with add.

The operation of testing whether an index is valid is called **bounds-checking**. Bounds-checking makes it easier to catch programming errors that can often go unnoticed when you work with traditional arrays.

### Selecting elements in a vector

Even though the **get** and **set** methods are easy to use, hardly anyone actually calls these methods. One of the characteristics of C++ that sets it apart from most other languages is that classes can override the definition of the standard operators. This feature makes it possible for the **Vector** class to support the more traditional syntax of using square brackets to specify the desired index. Thus, to select the element at position i, you can use the expression **vec[i]**, just as you would with a traditional array. You can, moreover, change the value of that element by assigning a new value to **vec[i]**. For example, you can set element 3 in **vec** to 70 by writing

```
vec[3] = 70;
```

The resulting syntax is marginally shorter than calling **set**, but is more evocative of the array operations that the **Vector** class is designed to emulate.

The index used to select an element from an array can be any expression that evaluates to an integer. One of the most common index expressions is the index of a **for** loop that cycles through each of the index values in order. The general pattern for cycling through the index positions in a vector looks like this:

```
for (int i = 0; i < vec.size(); i++) {
    loop body;
}
```

Inside the loop body, you can refer to the current element as **vec[i]**.

As an example, the following code writes out the contents of the vector **vec** as a comma-separated list enclosed in square brackets:

```
cout << "[";
for (int i = 0; i < vec.size(); i++) {
    if (i > 0) cout << ", ";
    cout << vec[i];
}
cout << "]" << endl;
```

If you were to execute this code given the most recent contents of **vec**, you would see the following output on the screen:

![](img/0b1a45d6f24e03accf8c3b950de16661_213_0.png)

## Passing a Vector object as a parameter

The code at the end of the preceding section is so useful (particularly when you're debugging and need to see what values a vector contains), that it is worth defining a function for this purpose. At one level, encapsulating the code inside a function is easy; all you have to do is add the appropriate function header, like this:

```
void printVector(Vector<int>& vec) {
  cout << "[";
  for (int i = 0; i < vec.size(); i++) {
    if (i > 0) cout << ", ";
    cout << vec[i];
  }
  cout << "]" << endl;
}
```

The header line, however, involves one subtlety that you have to understand before you can use collection classes effectively. As described in Chapter 2, the & before the parameter name indicates that the argument vec is passed by reference, which means that the value in the function is shared with the value in the caller. Call-by-reference is more efficient than C++'s default model of call-by-value, which would require copying every element in the vector. In the printVector example, there is no reason to make that copy, so call-by-reference represents a more efficient design.

Perhaps more importantly, using call-by-reference makes it possible to write functions that change the contents of a vector. As an example, the following function deletes any zero-valued elements from a vector of integers:

```
void removeZeroElements(Vector<int>& vec) {
  for (int i = vec.size() - 1; i >= 0; i--) {
    if (vec[i] == 0) vec.removeAt(i);
  }
}
```

The for loop cycles through each element and checks whether its value is 0. If so, the function calls removeAt to delete that element from the vector. To ensure that removing an element doesn’t change the positions of elements that have not yet been checked, the `for` loop starts at the end of the vector and runs backwards.

This function depends on the use of call-by-reference. If you had left out the ampersand in this header line, `removeZeroElements` would have no effect at all. The code would remove the zero elements from the local copy of `vec`, but not from the vector the caller supplied. When `removeZeroElements` returns, that copy goes away, leaving the original vector unchanged. This kind of error is easy to make, and you should learn to look for it when your programs go wrong.

The **ReverseFile** program in Figure 5-1 shows a complete C++ program that uses **Vector** to display the lines from a file in reverse order. The functions `promptUserForFile` and `readEntireFile` will come in handy in a variety of applications. For this reason, both of these functions—along with many other useful functions for working with files—are included in the `filelib.h` library listed in Appendix A.

## Creating a Vector of a predefined size

The examples you have seen up to this point start out with an empty vector and then add elements to it, one at a time. In many applications, building up a vector one element at a time is tedious, particularly if you know the size of the vector in advance. In such cases, it makes more sense to specify the number of elements as part of the declaration.

As an example, suppose that you wanted to create a vector to hold the scores for each hole on an 18-hole golf course. The strategy you already know is to create an empty `Vector<int>` and then add 18 elements to it using a `for` loop, as follows:

```cpp
const int N_HOLES = 18;

Vector<int> golfScores;
for (int i = 0; i < N_HOLES; i++) {
    golfScores.add(0);
}
```

A better approach is to include the size as a parameter to the declaration like this:

```cpp
Vector<int> golfScores(N_HOLES);
```

This declaration creates a `Vector<int>` with `N_HOLES` elements, each of which is initialized to 0 for a `Vector` of type `int`. The effect of these two code fragments is the same. Each of them creates a `Vector<int>` filled with 18 zero values. The first form requires the client to initialize the elements; the second hands that responsibility off to the `Vector` class itself.
