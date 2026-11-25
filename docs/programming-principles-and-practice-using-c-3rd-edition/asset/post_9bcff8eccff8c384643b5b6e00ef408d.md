
### 4.5.3 Error reporting

Let’s consider a slightly different question: Once you have checked a set of arguments and found an error, what should you do? Sometimes you can return an “error value.” For example:

```
char ask_user(string question)
// ask user for a yes-or-no answer;
// return 'b' to indicate a bad answer (i.e., not yes or no)
{
    cout << question << "? (yes or no)";
    string answer;
    cin >> answer;
    if (answer=="y" || answer=="yes")
        return 'y';
    if (answer=="n" || answer=="no")
        return 'n';
    return 'b'; // 'b' for "bad answer"
}
```

```
int area(int length, int width)
// calculate area of a rectangle;
// return -1 to indicate a bad argument
{
    if (length<=0 || width<=0)
        return -1;
    return length*width;
}
```

That way, we can have the called function do the detailed checking, while letting each caller handle the error as desired. This approach seems like it could work, but it has a couple of problems that make it unusable in many cases:

- Now both the called function and all callers must test. The caller has only a simple test to do but must still write that test and decide what to do if it fails.
- A caller can forget to test. That can lead to unpredictable behavior further along in the program.
- Many functions do not have an “extra” return value that they can use to indicate an error. For example, a function that reads an integer from input (such as cin’s operator>>) can obviously return any int value, so there is no int that it could return to indicate failure.

The second case above – a caller forgetting to test – can easily lead to surprises. For example:

```
int f(int x, int y, int z)
{
    int area1 = area(x,y);
    if (area1<0)
        error("non-positive area");
    int area2 = framed_area(1,z);
    int area3 = framed_area(y,z);
    double ratio = double(area1)/area3;
    // ...
}
```

Do you see the errors? This kind of error is hard to find because there is no obvious “wrong code” to look at: the error is the absence of a test.

> TRY THIS
> Test this program with a variety of values. Print out the values of area1, area2, area3, and ratio. Insert more tests until all errors are caught. How do you know that you caught all errors? This is not a trick question. In this particular example, you can give a valid argument for having caught all errors.

There is another solution that deals with that problem: using exceptions.

## 4.6 Exceptions

Like most modern programming languages, C++ provides a mechanism to help deal with errors: exceptions. The fundamental idea is to separate detection of an error (which should be done in a called function) from the handling of an error (which should be done in the calling function) while ensuring that a detected error cannot be ignored; that is, exceptions provide a mechanism that allows us to combine the best of the various approaches to error handling we have explored so far. Nothing makes error handling easy, but exceptions make it easier.

The basic idea is that if a function finds an error that it cannot handle and it cannot expect its immediate caller to handle, it does not return normally; instead, it throws an exception indicating what went wrong. Any direct or indirect caller can catch the exception, that is, specify what to do if the called code used throw. A function expresses interest in exceptions by using a try-block (as described in the following subsections) listing the kinds of exceptions it wants to handle in the catch parts of the try-block. If no caller catches an exception, the program terminates.

We’ll come back to exceptions much later (§18.3, §18.4, §18.5) to see how to use them in more advanced ways. For now, just use them to report errors that cannot be handled locally. That is, use exceptions for errors that are considered “exceptional.” That does not mean every problem that a function cannot handle. For example, when we try to open a file, it is not exceptional for the file not being available or not being usable in the way we requested. So, the function trying to open the file must be ready to handle such an error; see §9.3.

### 4.6.1 Bad arguments

Here is a version of area() using exceptions:

```cpp
class Bad_area { }; // a type specifically for reporting errors from area()

int area(int length, int width)
// calculate area of a rectangle;
// throw a Bad_area exception in case of a bad argument
{
    if (length<=0 || width<=0)
        throw Bad_area{};
    return length*width;
}
```

That is, if the arguments are OK, we return the area as always; if not, we get out of area() using the throw, hoping that some catch will provide an appropriate response. Bad_area is a new type we define with no other purpose than to provide something unique to throw from area() so that some catch can recognize it as the kind of exception thrown by area(). User-defined types (classes and enumeration) will be discussed in Chapter 9. The notation Bad_area{} means “Make an object of type Bad_area with the default value,” so throw Bad_area{} means “Make an object of type Bad_area and throw it.”

```cpp
void test(int x, int y, int z)
{
    int area1 = area(x,y);
    int area2 = framed_area(1,z);
    int area3 = framed_area(y,z);
    double ratio = area1/area3;
}

int main()
{
    try {
        test(-1,2,4);
    }
    catch (Bad_area) {
        cout << "Oops! bad arguments to area()\n";
    }
}
```

First note that this handles all calls to area(), both the one in main() and the two through framed_area(). Second, note how the handling of the error is cleanly separated from the detection of the error: main() knows nothing about which function did a throw Bad_area(), and area() knows nothing about which function (if any) cares to catch the Bad_area exceptions it throws. This separation is especially important in large programs written using many libraries. In such programs, nobody can “just deal with an error by putting some code where it’s needed,” because nobody would want to modify code in both the application and in all of the libraries.

### 4.6.2 Range errors

Most real-world code deals with collections of data; that is, it uses all kinds of tables, lists, etc. of data elements to do a job. In the context of C++, we often refer to “collections of data” as containers. The most common and useful standard-library container is the vector we introduced in §3.6. A vector holds a number of elements, and we can determine that number by calling the vector’s size() member function. The general notation [low:high) means indices from low to high–1, that is, including low but not high.

![](img/6af7720f6819df1efc73b9c641320024_107_0.png)

What happens if we try to use an element with an index (subscript) that isn't in the valid range [0:v.size())? Before answering that question, we should pose another question:

Why would you do that?

After all, you know that a subscript for v should be in the range [0,v.size()), so just be sure that's always so! As it happens, that's easy to say but sometimes hard to do. Consider this plausible code:

```cpp
vector<int> v;
for (int i; cin>>i;)        // i a vector of ints
    v.push_back(i);         // get values
for (int i = 0; i<v.size(); ++i)    // print values
    cout << "v[" << i << "] == " << v[i] << "\n";
```

Do you see the error? Please try to spot it before reading on. It's not an uncommon error. We have made such errors ourselves – especially late at night when we were tired. Errors are always more common when you are tired or rushed. We use 0 and size() to try to make sure that i is always in range when we do v[i].

![](img/6af7720f6819df1efc73b9c641320024_108_0.png)

Unfortunately, we made a mistake. Look at the for-loop: the termination condition is i<=v.size() rather than the correct i<v.size(). This has the unfortunate consequence that if we read in five integers we'll try to write out six. We try to read v[5], which is one beyond the end of the vector. This kind of error is so common and “famous” that it has several names: it is an example of an off-by-one error, a range error because the index (subscript) wasn't in the range required by the vector, and a bounds error because the index was not within the limits (bounds) of the vector.

Why didn't we use a range-for-statement to express that loop? With a range-for, we cannot get the end of the loop wrong. However, for this loop, we wanted not only the value of each element but also the indices (subscripts). A range-for doesn't give that without extra effort.

Here is a simpler version that produces the same range error as the loop:

```cpp
vector<int> v(5);
int x = v[5];
```

However, we doubt that you'd have considered that realistic and worth serious attention.

So what actually happens when we make such a range error? The subscript operation of vector knows the size of the vector, so it can check (and the vector we are using does; see §3.6 and §18.3). If that check fails, the subscript operation throws an exception of type out_of_range. So, if the off-by-one code above had been part of a program that caught exceptions, we would at least have gotten a decent error message:

```cpp
int main()
{
try {
    vector<int> v;        // a vector of ints
    for (int x; cin>>x; )
        v.push_back(x);   // set values
    for (int i = 0; i<=v.size(); ++i) // print values
        cout << "v[" << i << "] == " << v[i] << "\n";
}
```
