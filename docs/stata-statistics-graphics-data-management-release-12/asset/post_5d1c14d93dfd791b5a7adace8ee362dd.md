
### Example 1: Scalar keys and scalar contents

```
: A = asarray_create()
: asarray(A, "bill", 1.25)
: asarray(A, "mary", 2.75)
: asarray(A, "dan", 1.50)
: asarray(A, "bill")
1.25
: asarray(A, "mary")
2.75
: asarray(A, "mary", 3.25)
: asarray(A, "mary")
3.25
: sum = 0
> for (loc=asarray_first(A); loc!=NULL; loc=asarray_next(A, loc)) {
>     sum = sum + asarray_contents(A, loc)
> }
sum
6
: sum/asarray_elements(A)
2
```

### Example 2: Scalar keys and matrix contents

```
: A = asarray_create()
: asarray(A, "Count", (1,2)\3,4)
: asarray(A, "Hilbert", Hilbert(3))
: asarray(A, "Count")
      1   2
    1   1   2
    2   3   4
: asarray(A, "Hilbert")
[symmetric]
          1       2       3
    1     1      .3333333333
    2     .5     .3333333333
    3   .3333333333      .25      .2
```

### Example 3: Vector keys and scalar contents; sparse matrix

```
: A = asarray_create("real", 2)
: asarray_notfound(A, 0)
: asarray(A, ( 1, 1), 1)
: asarray(A, (1000, 999), 5)
: asarray(A, (1000, 1000), 1)
: asarray(A, (1000, 1001), 5)
: asarray(A, (1,1))
1
: asarray(A, (2,2))
0
: // one way to get the trace:
: trace = 0
: for (i=1; i<=1000; i++) trace = trace + asarray(A, (i,i))
: trace
2
: // another way to get the trace
: trace = 0
: for (loc=asarray_first(A); loc!=NULL; loc=asarray_next(A, loc)) {
>     index = asarray_key(A, loc)
>     if (index[1]==index[2]) {
>         trace = trace + asarray_contents(A, loc)
>     }
> }
: trace
2
```

### Setting the efficiency parameters

The syntax asarray_create() is

```
A = asarray_create(keytype, keydim, minsize, minratio, maxratio)
```

All arguments are optional. The first two specify the characteristics of the key and their use has already been illustrated. The last three are efficiency parameters. In most circumstances, we recommend you do not specify them. The default values have been chosen to produce reasonable execution times with reasonable memory consumption.

asarray() works via hash tables. Say we wish to record n entries. The idea is to allocate a hash table of N rows, where N can be less than, equal to, or greater than n. When one needs to find the element corresponding to a key, one calculates a function of the key, called a hash function, that returns an integer h from 1 to N. One first looks in row h. If row h is already in use and the keys are different, we have a collision. In that case, we have to allocate a duplicates list for the hth row and put the duplicate keys and contents into that list. Collisions are bad because, when they occur, asarray() must allocate a duplicate list, requiring both time and memory, though it does not require much. When retrieving results, if row h has a duplicates list, asarray() has to search the list, which it does sequentially, and that takes extra time: two hash tables work best when collisions happen rarely.

Obviously, collisions are certain to occur if N < n. Note, however, that although performance suffers, the method does not break. A hash table of N can hold any number of entries, even if N < n.

Performance depends on details of implementation. We have examined the behavior of asarray() and discovered that collisions rarely occur when n/N = 0.75. When n/N = 1.5, performance suffers, but not by as much as you might expect. Around n/N = 2, performance degrades considerably.

When you add or remove an element, asarray() examines n/N and considers rebuilding the table with a larger or smaller N: it rebuilds the table when n/N is large to preserve efficiency. It rebuilds the table when n/N is small to conserve memory. Rebuilding the table is a computer-intensive operation, and so should not be performed too often.

In making these decisions, asarray() uses three parameters:

maxratio: When n/N >= maxratio, the table is upsized to N = 1.5n.

minratio: When n/N <= minratio/1.5, the table is downsized to N = 1.5n. (For an exception, see minsize.)

minsize: If the new N < 1.5*minsize, the table is downsized to N = 1.5*minsize if it is not already that size.

The default values of the three parameters are 1.5, 0.5, and 100. You can reset them, though you are unlikely to improve on the default values of minratio and maxratio.

You can improve on minsize when you know the number of elements that will be in the table and that number is greater than 100. For instance, if you know the table will contain at least 1,000 elements, starting minsize at 1,000, which implies N = 1,500, will prevent two rescalings, namely, from 150 to 451, and from 451 to 1,354. This saves a little time.

You can also turn off the resizing features. Setting minratio to 0 turns off downsizing. Setting maxratio to . (missing) turns off upsizing. You might want to turn off both downsizing and upsizing if you set minsize sufficiently large for your problem.

We would never recommend turning off upsizing alone, and we seldom would recommend turning off downsizing alone. In a program where it is known that the array will exist for only a short time, however, turning off downsizing can be efficient. In a program where the array might exist for a considerable time, turning off downsizing is dangerous because then the array could only grow (and probably will).

### Conformability

asarray_create(keytype, keydim, minsize, minratio, maxratio):

| Parameter | Size |
|---|---|
| keytype | 1 x 1 (optional) |
| keydim | 1 x 1 (optional) |
| minsize | 1 x 1 (optional) |
| minratio | 1 x 1 (optional) |
| maxratio | 1 x 1 (optional) |
| result | transmorphic |

asarray(A, key, a):

| Parameter | Size |
|---|---|
| A | transmorphic |
| key | 1 x keydim |
| a | r_c x c_key |
| result | void |

asarray(A, key):

| Parameter | Size |
|---|---|
| A | transmorphic |
| key | 1 x keydim |
| result | r_c x c_key |

asarray_remove(A, key):

| Parameter | Size |
|---|---|
| A | transmorphic |
| key | 1 x keydim |
| result | void |

asarray_contains(A, key), asarray_elements(A, key):

| Parameter | Size |
|---|---|
| A | transmorphic |
| key | 1 x keydim |
| result | 1 x 1 |

asarray_keys(A, key):

| Parameter | Size |
|---|---|
| A | transmorphic |
| key | 1 x keydim |
| result | n x keydim |

asarray_first(A):

| Parameter | Size |
|---|---|
| A | transmorphic |
| result | transmorphic |

asarray_first(A, loc):

| Parameter | Size |
|---|---|
| A | transmorphic |
| loc | transmorphic |
| result | transmorphic |

asarray_key(A, loc):

| Parameter | Size |
|---|---|
| A | transmorphic |
| loc | transmorphic |
| result | 1 x keydim |

asarray_contents(A, loc):

| Parameter | Size |
|---|---|
| A | transmorphic |
| loc | transmorphic |
| result | N_Key x N_Key |

asarray_notfound(A, notfound):

| Parameter | Size |
|---|---|
| A | transmorphic |
| notfound | r x c |
| result | void |

asarray_notfound(A):

| Parameter | Size |
|---|---|
| A | transmorphic |
| result | r x c |

### Diagnostics

None.

### Also see

- [M-5] hash() — Jenkins' one-at-a-time hash function
- [M-4] manipulation — Matrix manipulation
- [M-4] programming — Programming functions

## [M-5] ascii() — Manipulate ASCII codes

### Syntax

```
real rowvector ascii(string scalar s)
string scalar char(real rowvector c)
```

### Description

ascii(s) returns a row vector containing the ASCII codes corresponding to s. For instance, ascii("abc") returns (97, 98, 99).

char(c) returns a string consisting of the specified ASCII codes. For instance, char((97, 98, 99)) returns "abc".

### Conformability

ascii(s):

| Parameter | Size |
|---|---|
| s | 1 x 1 |
| result | 1 x strlen(s) |

char(c):

| Parameter | Size |
|---|---|
| c | 1 x n, n >= 0 |
| result | 1 x 1 |

### Diagnostics

ascii(s) returns J(1,0,.) if strlen(s)==0.

In char(c), if any element of c is outside the range 0 to 255, the returned string is terminated at that point. For instance, char((97,98,99,1000,97,98,99))="abc".

char(J(1,0,.)) returns "".

### Also see

- [M-4] string — String manipulation functions

## [M-5] assert() — Abort execution if false

### Syntax

```
void assert(real scalar r)
void assert_eq(transmorphic matrix A, transmorphic matrix B)
```

### Description

assert(r) produces the error message "assertion is false" and aborts with error if r == 0.

assert_eq(A, B) is logically equivalent to assert(A==B). If the assertion is false, however, information is presented on the number of mismatches.

### Remarks

In the midst of complicated code, you know that a certain calculation must produce a result greater than 0, but you worry that perhaps you have an error in your code:

```
...
assert(n>0)
...
```

In another spot, you have produced matrix A and know every element of A should be positive or zero:

```
...
assert(A:>=0)
...
```

Once you are convinced that your function works, these verifications should be removed. In a third part of your code, however, the problem is different if the number of rows r exceed the number of columns c. In all the cases you need to use it, however, r will be less than c, so you are not much interested in programming the alternative solution:

```
...
assert(rows(PROBLEM) < cols(PROBLEM))
...
```

Leave that one in.

### Conformability

assert(r):

| Parameter | Size |
|---|---|
| r | 1 x 1 |
| result | void |
