# ### 4.5.5  Algorithm Overview

A general definition of an algorithm is “a finite set of rules which gives a sequence of operations for solving a specific set of problems [and] has five important features: Finiteness ... Definiteness ... Input ... Output ... Effectiveness” [Knuth,1968,§1.1]. In the context of the C++ standard library, an algorithm is a function template operating on sequences of elements.

The standard library provides dozens of algorithms. The algorithms are defined in namespace *std* and presented in the `<algorithm>` header. These standard-library algorithms all take sequences as inputs (§4.5). A half-open sequence from **b** to **e** is referred to as **[b:e)**. Here are a few I have found particularly useful:

| Selected Standard Algorithms | | | 
| :--- | :--- | :--- | 
| **p=find(b,e,x)** | | **p** is the first **p** in **[b:e)** so that *\*p==x* |
| **p=find_if(b,e,f)** | | **p** is the first **p** in **[b:e)** so that *f(\*p)==true* |
| **n=count(b,e,x)** | | **n** is the number of elements **x** in **[b:e)** so that *\*q==x* |
| **n=count_if(b,e,f)** | | **n** is the number of elements **x** in **[b:e)** so that *f(\*q,x)* |
| **replace(b,e,v,v2)** | | Replace elements **\*q** in **[b:e)** so that *\*q==v* by **v2** |
| **replace_if(b,e,f,v2)** | | Replace elements **\*q** in **[b:e)** so that *f(\*q)* by **v2** |
| **p=copy(b,e,out)** | | Copy **[b:e)** to **[out:p)** |
| **p=copy_if(b,e,out,f)** | | Copy elements **\*q** from **[b:e)** so that *f(\*q)* to **[out:p)** |
| **p=unique_copy(b,e,out)** | | Copy **[b:e)** to **[out:p)**; don’t copy adjacent duplicates |
| **sort(b,e)** | | Sort elements of **[b:e)** using *<as the sorting criterion* |
| **sort(b,e,f)** | | Sort elements of **[b:e)** using **f** as the sorting criterion |
| **(p1,p2)=equal_range(b,e,v)** | **[p1:p2)** is the subsequence of the sorted sequence **[b:e)** | |
| | with the value **v**; basically a binary search for **v** | |
| **p=merge(b,e,b2,e2,out)** | | Merge two sorted sequences **[b:e)** and **[b2:e2)** into **[out:p)** |

These algorithms, and many more (see Chapter 32), can be applied to elements of containers, *strings*, and built-in arrays.

# ### 4.5.6  Container Algorithms

A sequence is defined by a pair of iterators **[begin:end)**. This is general and flexible, but most often, we apply an algorithm to a sequence that is the contents of a container. For example:

```
```cpp
sort(v.begin(),v.end());
```
```

Why don’t we just say *sort(v)*? We can easily provide that shorthand:

```
```cpp
namespace Estd {
    using namespace std;

    template<class C>
    void sort(C& c) {
        sort(c.begin(),c.end());
    }
}
```
```