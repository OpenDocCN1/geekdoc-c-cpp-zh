Now c.size() == 10000, and c.capacity() >= 10000.

Next, we erase all but the first ten elements:

```
c.erase( c.begin()+10, c.end() );
```

Now c.size() == 10, and we know we don't need all that extra capacity, but the following line does not shrink c's internal buffer to fit:

```
c.reserve( 10 );
```

The reason that the last line in Example 7-2(a) does not do what one might expect is that calling reserve() will never shrink the vector's capacity. Calling reserve() can only increase the capacity, or do nothing if the capacity is already sufficient.

Fortunately, there is a right way to get the intended effect:

```
// Example 7-2(b): The right way to shrink-to-fit a vector.
//
vector<Customer> c( 10000 );
// ...now c.capacity() >= 10000...

// erase all but the first 10 elements
c.erase( c.begin()+10, c.end() );

// the following line does shrink c's
// internal buffer to fit (or close)
vector<Customer>( c ).swap( c );

// ...now c.capacity() == c.size(), or
// perhaps a little more than c.size()
```

Do you see how the shrink-to-fit statement works? It's a little subtle:

+   1. First, we create a temporary (unnamed) vector<Customer> and initialize it to hold the same contents as c. The salient difference between the temporary vector and c is that, while c still carries around a lot of extra capacity in its oversize internal buffer, the temporary vector has just enough capacity to hold its copy of c's contents. (Some implementations may choose to round up the capacity slightly to their next larger "chunk size," with the result that the capacity actually ends up being slightly larger than the size of the contents.)

+   2. Next, we call swap() to exchange the internals of c with the temporary vector. Now the temporary vector owns the oversize buffer with the extra capacity that we're trying to get rid of, and c owns the "right-sized" buffer with the just-enough capacity.

+   3. Finally, the temporary vector goes out of scope, carrying away the old oversize buffer with it. The old buffer is deleted when the temporary vector is destroyed. All we're left with is c itself, but now c has a "right-sized" capacity.