
arrays, and know them well, to be able to cope with older code and with code written by people who don’t appreciate the advantages of vector.

So, what is an array? How do we define an array? How do we use an array? An array is a homogeneous sequence of objects allocated in contiguous memory; that is, all elements of an array have the same type and there are no gaps between the objects of the sequence. The elements of an array are numbered from 0 upward. In a declaration, an array is indicated by “square brackets”:

```
const int max = 100;
int gal[max];        // a global array (of 100 ints); “lives forever”

void f(int n)
{
    char lac[20];    // local array; “lives” until the end of scope
    int lai[60];
    double lad[n];   // error: array size not a constant
    // ...
}
```

Note the limitation: the number of elements of a named array must be known at compile time. If you want the number of elements to be a variable, you must put it on the free store and access it through a pointer. That’s what vector does with its array of elements.

Just like the arrays on the free store, we access named arrays using the subscript and dereference operators ([] and *). For example:

```
void f2()
{
    char lac[20];    // local array; “lives” until the end of scope

    lac[7] = '*';
    *lac = 'b';      // equivalent to lac[0]='b';

    lac[-2] = 'b';   // huh?
    lac[200] = 'c';  // huh?
}
```

This function compiles, but we know that “compiles” doesn’t mean “works correctly.” The use of [] is obvious, but there is no range checking, so f2() compiles, and the result of writing to lac[-2] and lac[200] is (as for all out-of-range access) usually disastrous. Don’t do it! Arrays do not range check. Again, we are dealing directly with physical memory here; don’t expect “system support.”

But couldn't the compiler see that lac has just 20 elements so that lac[200] is an error? A compiler could, but as far as we know no production compiler does. The problem is that keeping track of array bounds at compile time is impossible in general, and catching errors in the simplest cases (like the one above) only is not very helpful.

### 18.6.1 Pointers to array elements

A pointer can point to an element of an array. Consider:

```
double ad[10];
double * p = &ad[5]; // point to ad[5]
```

We now have a pointer p to the double known as ad[5]:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_683_0.png)

We can subscript and dereference that pointer:

```
*p = 7;
p[2] = 6;
p[-3] = 9;
```

We get

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_683_1.png)

That is, we can subscript the pointer with both positive and negative numbers. As long as the resulting element is in range, all is well. However, access outside the range of the array pointed into is illegal (as with free-store-allocated arrays; see §17.4.3). Typically, access outside an array is not detected by the compiler and (sooner or later) is disastrous.

Once a pointer points into an array, addition and subscripting can be used to make it point to another element of the array. For example:

```
p += 2;          // move p 2 elements to the right
```

We get

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_684_0.png)

And

```
p -= 5;          // move p 5 elements to the left
```

We get

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_684_1.png)

Using +, -, +=, and -= to move pointers around is called pointer arithmetic. Obviously, if we do that, we have to take great care to ensure that the result is not a pointer to memory outside the array:

```
p += 1000;          // insane: p points into an array with just 10 elements
double d = *p;      // illegal: probably a bad value
double d = *p;      // definitely an unpredictable value
*p = 12.34;         // illegal: probably scrambles some unknown data
```

Unfortunately, not all bad bugs involving pointer arithmetic are that easy to spot. The best policy is usually simply to avoid pointer arithmetic.

The most common use of pointer arithmetic is incrementing a pointer (using ++) to point to the next element and decrementing a pointer (using --) to point to the previous element. For example, we could print the value of ad’s elements like this:

```
for (double* p = &ad[0]; p<&ad[10]; ++p) cout << *p << '\n';
```

Or backward:

```
for (double* p = &ad[9]; p>=&ad[0]; --p) cout << *p << '\n';
```

This use of pointer arithmetic is not uncommon. However, we find the last (“backward”) example quite easy to get wrong. Why &ad[9] and not &ad[10]? Why >= and not >? These examples could equally well (and equally efficiently) be done using subscripting. Such examples could be done equally well using subscripting into a vector, which is more easily range checked.

Note that most real-world uses of pointer arithmetic involve a pointer passed as a function argument. In that case, the compiler doesn’t have a clue how many elements are in the array pointed into: you are on your own. That is a situation we prefer to stay away from whenever we can.

Why does C++ have (allow) pointer arithmetic at all? It can be such a bother and doesn’t provide anything new once we have subscripting. For example:

```
double* p1 = &ad[0];
double* p2 = p1+7;
double* p3 = &p1[7];
if (p2 != p3) cout << "impossible!\n";
```

Mainly, the reason is historical. These rules were crafted for C decades ago and can’t be removed without breaking a lot of code. Partly, there can be some convenience gained by using pointer arithmetic in some important low-level applications, such as memory managers.

### 18.6.2 Pointers and arrays

The name of an array refers to all the elements of the array. Consider:

```
char ch[100];
```

The size of ch, sizeof(ch), is 100. However, the name of an array turns into (“decays to”) a pointer with the slightest excuse. For example:

```
char* p = ch;
```

Here p is initialized to &ch[0] and sizeof(p) is something like 4 (not 100).

This can be useful. For example, consider a function strlen() that counts the number of characters in a zero-terminated array of characters:

```
int strlen(const char* p)     // similar to the standard library strlen()
{
    int count = 0;
    while (*p) {++count; ++p;}
    return count;
}
```

We can now call this with strlen(ch) as well as strlen(&ch[0]). You might point out that this is a very minor notational advantage, and we'd have to agree.

One reason for having array names convert to pointers is to avoid accidentally passing large amounts of data by value. Consider:

```
int strlen(const char a[])     // similar to the standard library strlen()
{
    int count = 0;
    while (a[count]) {++count;}
    return count;
}
```

```
char lots [100000];

void f()
{
    int nchar = strlen(lots);
    // ...
}
```

Naively (and quite reasonably), you might expect this call to copy the 100,000 characters specified as the argument to strlen(), but that's not what happens. Instead, the argument declaration char p[] is considered equivalent to char* p, and the call strlen(lots) is considered equivalent to strlen(&lots[0]). This saves you from an expensive copy operation, but it should surprise you. Why should it surprise you? Because in every other case, when you pass an object and don't explicitly declare an argument to be passed by reference (§8.5.3-6), that object is copied.

Note that the pointer you get from treating the name of an array as a pointer to its first element is a value and not a variable, so you cannot assign to it:

```
char ac[10];
ac = new char [20];    // error: no assignment to array name
&ac[0] = new char [20];  // error: no assignment to
```

Finally! A problem that the compiler will catch!

As a consequence of this implicit array-name-to-pointer conversion, you can't even copy arrays using assignment:

```
int x[100];
int y[100];
// ...
x = y;          // error
int z[100] = y; // error
```

This is consistent, but often a bother. If you need to copy an array, you must write some more elaborate code to do so. For example:

```
for (int i=0; i<100; ++i) x[i]=y[i];    // copy 100 ints
memcpy(x,y,100*sizeof(int));            // copy 100*sizeof(int) bytes
copy(y,y+100, x);                       // copy 100 ints
```

Note that the C language doesn't support anything like vector, so in C, you must use arrays extensively. This implies that a lot of C++ code uses arrays (§27.1.2). In particular, C-style strings (zero-terminated arrays of characters; see §27.5) are very common.

If we want assignment, we have to use something like the standard library vector. The vector equivalent to the copying code above is

```
vector<int> x(100);
vector<int> y(100);
// ...
x = y;          // copy 100 ints
```

### 18.6.3 Array initialization

An array of chars can be initialized with a string literal. For example:

```
char ac[] = "Beorn";      // array of 6 chars
```

Count those characters. There are five, but ac becomes an array of six characters because the compiler adds a terminating zero character at the end of a string literal:

| ac: | 'B' | 'e' | 'o' | 'r' | 'n' | 0 |
| --- | --- | --- | --- | --- | --- | --- |
| | | | | | | |
