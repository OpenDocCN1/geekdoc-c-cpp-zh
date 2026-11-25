From the operations offered, we can see that wherever we can use an output iterator or an input iterator, we can use a forward iterator. A bidirectional iterator is also a forward iterator, and a random-access iterator is also a bidirectional iterator. Graphically, we can represent the iterator categories like this:

![](bbox=[0.215, 0.192, 0.785, 0.382])

Note that since the iterator categories are not classes, this hierarchy is not a class hierarchy implemented using derivation. There are concepts (§18.1.3) representing these iterator categories.

For each iterator category, there is a corresponding range category. For example:

```
template< input_iterator In >
    // ill simplified
    In find(In b, In e);
```

```
template< random_access_iterator R >
    ranges::iterator_t<R> find(R r);
```

Naturally, since R is an input_range, its iterator, referred to as iterator_t<R>, is an input_iterator. You may wonder how we can have an input range when we can’t have a pointer to the end of input, but the notion of iterators is sufficiently flexible to cope with the idea of “from the start of input to the end of input” (§20.6.4).

# 20.7.2 Output ranges

The standard library offers output iterators, but unfortunately not output ranges. That’s a pity because an output range can be used to catch range errors. An output range is like an output iterator that kept track of which element in the range we are writing to. Consider a simple implementation of this idea:

```
template< ranges::range R >
class Output_range {
    public:
        using value_type = ranges::range_value_t<R>;
        using difference_type = int;

        Output_range(R r) : b{r.begin()}, e{ r.end() }, p{ b } { }

```