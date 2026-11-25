If first creating the object and then copying it seems awkward or potentially inefficient, we can construct the object directly in a newly allocated element slot of the sequence:

```
v.emplace_back("Cambridge",1209);
```

Emplace means “put in place” or “put in position.”

Note that pop operations do not return a value. Had they done so, a copy constructor throwing an exception could have seriously complicated the implementation. Use front() and back() (§B.4.5) to access stack and queue elements. We have not recorded the complete set of requirements here; feel free to guess (your compiler will usually tell you if you guessed wrong) and to consult more detailed documentation.

# B.4.7 List operations

Containers provide list operations:

| List operations | |
|---|---|
| q=c.insert(p,x) | Add x before p. |
| q=c.insert(p,n,x) | Add n copies of x before p. |
| q=c.insert(p,first,last) | Add elements from [first:last) before p. |
| q=c.emplace(p,args) | Add T(args) before p; T is the value type of c. |
| q=c.erase(p) | Remove element at p from c. |
| q=c.erase(first,last) | Erase [first:last) of c. |
| c.clear() | Erase all elements of c. |

For insert() functions, the result, q, points to the last element inserted. For erase() functions, q points to the element that followed the last element erased.

# B.4.8 Size and capacity

The size is the number of elements in the container; the capacity is the number of elements that a container can hold before allocating more memory:

| Size and capacity | |
|---|---|
| x=c.size() | x is the number of elements of c. |
| c.empty() | Is c empty? |