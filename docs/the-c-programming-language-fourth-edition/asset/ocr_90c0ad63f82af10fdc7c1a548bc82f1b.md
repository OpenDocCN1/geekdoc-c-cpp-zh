# Chapter 17

+   [1] Prohibit copying of the base class: delete the copy operations (§17.6.4).

+   [2] Prevent conversion of a pointer to a derived to a pointer to a base: make the base class a private or protected base (§20.5).

The former would make the initializations of b2 and bb errors; the latter would make the call of naive() and the initialization of bb errors.

# 17.5.2 Move

The traditional way of getting a value from a to b is to copy it. For an integer in a computer's memory, that's just about the only thing that makes sense: that's what the hardware can do with a single instruction. However, from a general and logical point of view that's not so. Consider the obvious implementation of swap() exchanging the value of two objects:

```
template<class T>

void swap(T& a, T& b)
{

const T tmp = a;

// put a copy of a into tmp

a = b;

// put a copy of b into a

b = tmp; // put a copy of tmp into b

};
```