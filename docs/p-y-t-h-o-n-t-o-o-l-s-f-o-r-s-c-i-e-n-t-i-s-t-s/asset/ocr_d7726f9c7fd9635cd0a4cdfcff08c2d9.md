In this chapter, we'll explore the built-in data structures listed in Table 9-1, along with some of their main characteristics. Remember, *mutability* refers to whether something can be changed (mutated) after it's created. Immutable objects must be copied to a new object for their values to be altered, appended, or removed.

| Category | Data type | Mutability | Features | Examples |
|---|---|---|---|---|
| Sequence type | Tuple | Immutable | Fast, efficient, and unchangeable | (2, 5, 'Pluto', 4.56) |
| Sequence type | List | Mutable | Flexible with many built-in functions | [2, 5, 'Pluto', 4.56] |
| Set type | Set | Mutable | No duplicate elements, no fast searches | {2, 5, 'Pluto', 4.56} |
| Set type | Frozen set | Immutable | No duplicate elements, fast searches | frozenset({2, 5, 'Pluto', 4.56}) |
| Mapping type | Dictionary | Mutable | Maps unique keys to values | {'key': 'value'} |

Let's begin by looking at the simplest of these, the tuple.

# Tuples

A *tuple* (pronounced *TOO-pul*) is a fixed-length, iterable, immutable, ordered sequence of values. These values are typically referred to as *items* or *elements*. Here's an example of a tuple where each name represents an item:

```
('K. L. Putney', 'M. B. Clark', 'S. B. Vaughan')
```

> > **NOTE** An iterable is a collection of items that you can loop through, such as strings, tuples, lists, and sets. A sequence is a positionally ordered collection of items that acts as a single storage unit.

Tuples are a lot like strings, but whereas strings can contain only characters, tuples are heterogeneous and can hold any type of value, including mixtures of different types. You can even make tuples of tuples.

Tuples are less commonly used than the *list* data type, and they have fewer methods that work on them. But like the old saying goes, "horses for courses." There are times when tuples are preferable to other container types.

For example, because they're immutable, tuples make good places to store objects like passwords. When you use a tuple, other programmers will understand that you don't want those values to change. Tuples are also more memory efficient than lists due to their immutability, and tuple operations are smaller in size, making them slightly faster when working with many elements.