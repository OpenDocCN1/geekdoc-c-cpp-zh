
The difference is that, for perfectly normal C++ code, Example 9-2(a) can be legal when Example 9-2(b) is not. This is because in Example 9-2(a) there is a period of time during which objects exist simultaneously with the old and new values of a. In Example 9-2(b), there is no such overlap.

Consider what happens when we replace f() with list::erase(), and a with a list::iterator. Now the first form is valid:

```
// Example 9-3(a)
//
// l is a list<int>
// i is a valid non-end iterator into l
//
l.erase( i++ ); // OK, incrementing a valid iterator
```

But the second form is not:

```
// Example 9-3(b)
//
// l is a list<int>
// i is a valid non-end iterator into l
//
l.erase( i ); // error, i is not a valid iterator
i++;
```

The reason that Example 9-3(b) is incorrect is that the call to l.erase( i ) invalidates i, so you can no longer call operator++() on i afterward.

Warning: Some programmers do write code like Example 9-3(b), perhaps because of coding guidelines that have a blanket policy of discarding operations like ++ in function call statements. Programmers who write code like Example 9-3(b) may even be routinely getting away with it (and not realizing the danger) just because it happens to work on the current version of their compiler and library. But let them be warned: Code like Example 9-3(b) is not portable; it is not sanctioned by the standard, and it's likely to turn and bite them when they port to another compiler platform, or even just upgrade the one they're working on today. When it does bite, it will bite hard, because "using-an-invalid-iterator" bugs can be very difficult to find—unless you have the joy of working with a good checked library implementation during debugging, but then you'd already have been warned about such errors.

Some mothers (who are also software engineers) give the following three pieces of good advice, and we should always strive to follow them for our own good:

- 1. Don't run with scissors.
- 2. Don't play in traffic.
- 3. Don't use invalid iterators.

## Item 10: Template Specialization and Overloading
Difficulty: 6

How do you specialize and overload templates? When you do, how do you determine which template gets called? Try your hand at analyzing these 12 examples.

- 1. What is template specialization? Give an example.
- 2. What is partial specialization? Give an example.
- 3. Consider the following declarations:

```
template<class T1, typename T2>
void g( T1, T2 ); // 1
template<typename T> void g( T ); // 2
template<class T> void g( T, T ); // 3
template<class T> void g( T* ); // 4
template<class T> void g( T*, T ); // 5
template<class T> void g( T, T* ); // 6
template<class T> void g( int, T* ); // 7
template<> void g<int>( int ); // 8
void g( int, double ); // 9
void g( int ); // 10
```

Which of the above functions are invoked by each of the following? Identify the template parameter types, where appropriate.

```
int i;
double d;
float f;
complex<double> c;

g( i ); // a
g<int>( i ); // b
g( i, i ); // c
g( c ); // d
g( i, f ); // e
g( i, d ); // f
g( c, &c ); // g
g( i, &d ); // h
g( &d, &d ); // i
g( &d ); // j
g( d, &i ); // k
g( &i, &i ); // l
```

## SOLUTION

Templates provide C++'s most powerful form of genericity. They allow you to write generic code that works with many kinds of unrelated objects—for example, strings that contain various kinds of characters, containers that can hold arbitrary types of objects, and algorithms that can operate on arbitrary types of sequences.

- 1. What is template specialization? Give an example.

Template specialization lets templates deal with special cases. Sometimes, a generic algorithm can work much more efficiently for a certain kind of sequence (for example, when given random-access iterators), so it makes sense to specialize it for that case while using the slower but more generic approach for all other cases. Performance is a common reason to specialize, but it's not the only one. For example, you might also specialize a template to work with certain objects that don't conform to the normal interface expected by the generic template.

These special cases can be handled using two forms of template specialization: explicit specialization and partial specialization.

## Explicit Specialization

Explicit specialization lets you write a specific implementation for a particular combination of template parameters. For example, consider the following function template:

```
template<typename T> void sort( Array<T>& v ) { /* ... */ };
```

If we have a faster (or other specialized) way we want to deal with Arrays of char*'s, we could explicitly specialize sort() for that case:

```
template<> void sort<char*>( Array<char*>& );
```

The compiler will then choose the most appropriate template. For example:

```
Array<int> ai;
Array<char*> apc;
sort( ai ); // calls sort<int>
sort( apc ); // calls specialized sort<char*>
```

## Partial Specialization

### 2. What is partial specialization? Give an example.

For class templates only, you can define partial specializations that don't have to fix all the primary (unspecialized) class template's parameters.

Here is an example from the C++ standard [C++98], in 14.5.4 [temp.class.spec]. The first template is the primary template class:

```
template<typename T1, typename T2, int I>
class A
{ };        // #1
```

We can specialize this for the case when T2 is a T1*:

```
template<typename T, int I>
class A<T, T*, I> { };        // #2
```

Or for the case when T1 is any pointer:

```
template<typename T1, typename T2, int I>
class A<T1*, T2, I> { };      // #3
```

Or for the case when T1 is int and T2 is any pointer and I is 5:

```
template<typename T>
class A<int, T*, 5> { };      // #4
```

Or for the case when T2 is any pointer:

```
template<typename T1, typename T2, int I>
class A<T1, T2*, I> { };      // #5
```

Declarations 2 through 5 declare partial specializations of the primary template. The compiler will then choose the appropriate template. From [C++98] section 14.5.4.1 comes the following:

```
A<int, int, 1> a1;     // uses #1
A<int, int*, 1> a2;    // uses #2,
                         // T is int,
                         // I is 1
A<int, char*, 5> a3;   // uses #4, T is char
A<int, char*, 1> a4;   // uses #5, T1 is int,
                         // T2 is char,
                         // I is 1
A<int*, int*, 2> a5;   // ambiguous:
                         // matches #3 and #5
```

## Function Template Overloading

Now let's consider function template overloading. It isn't the same as specialization, but it's related to it.

C++ lets you overload functions, yet makes sure the right one is called:

```
int f( int );
long f( double );

int i;
double d;

f( i );   // calls f(int)
f( d );   // calls f(double)
```

Similarly, you can also overload function templates, which brings us to the final question:

### 3. Consider the following declarations:

```
template<typename T1, typename T2>
void g( T1, T2 );        // 1
template<typename T> void g( T );    // 2
template<typename T> void g( T, T ); // 3
template<typename T> void g( T* );   // 4
template<typename T> void g( T*, T ); // 5
template<typename T> void g( T, T* ); // 6
template<typename T> void g( int, T* ); // 7
template<typename T> void g( int, T* ); // 8
void g( int, double ); // 9
void g( int ); // 10
```

First, let's simplify things a little by noticing that there are two groups of overloads g() here: those that take a single parameter and those that take two parameters.

```
template<typename T1, typename T2>
void g( T1, T2 );        // 1
template<typename T> void g( T );    // 3
template<typename T> void g( T*, T ); // 5
template<typename T> void g( T, T* ); // 6
template<typename T> void g( int, T* ); // 7
void g( int, double ); // 9

template<typename T> void g( T ); // 2
template<typename T> void g( T* ); // 4
template<typename T> void g( int, T* ); // 8
void g( int ); // 10
```

Note that I deliberately didn't muddy the waters by including an overload with two parameters where the second parameter had a default. Had there been such a function,
