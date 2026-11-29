```
vector<xstring2,scoped_allocator_adaptor<My_alloc<xstring>,My_alloc<char>>>; Svec3 v3
{scoped_allocator_adaptor<My_alloc<xstring2>,My_alloc<char>>
{my_arena1}}; pttg10564057
```

Obviously, the first variant, Svec0, will be by far the most common, but for systems with serious memory-related performance constraints, the other versions (especially Svec2) can be important. A few more aliases would make that code a bit more readable, but it is good that this is not the kind of code you have to write every day.

The definition of scoped_allocator_adaptor is somewhat involved, but basically it is an allocator much like the default allocator (§34.4.1) that also keeps track of its “inner” allocator to be passed along for use by contained containers, such as string:

```
scoped_allocator_adaptor<OuterA,InnerA> (Abbreviated, §iso.20.12.1) (continues) rebind<T>::other
```

Alias for a version of this allocator allocating objects of type T

```
x=a.inner_allocator() x is the inner allocator; noexcept
```

```
x=a.outer_allocator() x is the outer allocator; noexcept
```

```
p=a.allocate(n)
```

Acquire space for n objects of value_type

# 1002 Memory and

# Resources

# Chapter 34

```
scoped_allocator_adaptor<OuterA,InnerA> (continued) (Abbreviated, §iso.20.12.1) p=a.allocate(n,hint)
```

Acquire space for n objects of value_type