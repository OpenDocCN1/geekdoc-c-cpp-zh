concrete examples in stages, so as to get a feel for the process of lifting. First we try to abstract away the data types so that we don't have e to be specific about

+   - double vs. int, or

+   - array vs. linked list.

# 702 Generic Programming

# Chapter 24

To do so, I write some pseudo code:

```
// pseudo code:
T sum(data)
// somehow parameter ize by the value type and the container type
{
T s = 0
while (not at end) {
s = s + current value
get next data element
}
return s
}
```