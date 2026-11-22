to think about this metric is by realizing that this is how the uniform distribution is achieved in the first place.

**No partial correlation.** There should be no correlation between any parts of input versus output bit strings. Again, this metric is related to both the above metrics but has its own unique underlying statistical mechanisms. Correlation is easy to measure. Simply take time series of partial strings in input versus output and see if the two correlate. You will have to try various combinations—that is, x bits from the head, tail, in the middle, etc.

**One-way function.** The statement is that it should be computationally infeasible to identify two keys that produce the same hash value or to identify a key that produces a given hash value. This metric is highly relevant in cryptography, but is not much useful for fast hashes.

# 14.4.5. Example Designs for Fast Hashing

There are two fundamental ways to create a fast hashing method:

+   1. Create a more efficient method to calculate hash keys while retaining the same level of quality (metrics were discussed above).

+   2. Use a simple—and therefore faster—hashing method and resolve quality problems algorithmically.

Arguably, these two methods are the opposite extremes, while the reality is a spectrum between the two. Regardless, the rest of this section will show how to go about writing each of the two algorithms.

The d-left method in [13] is a good example of a fast hashing method that attempts to retain the quality while speeding up calculations. The method uses multiple hash functions for its Bloom filter but proposes an algorithm that avoids using all the functions when calculating each key. In fact, each time the algorithm skips one of k functions, it saves calculation time. The study formulates the method as an optimization problem where the number of overflows is to be minimized. Some level of overflow is inevitable under the method since the space is minimized for faster access. The point therefore is to find a good balance in the trade-off between high number of overflows (basically lost/missed records) and fast hash calculations.