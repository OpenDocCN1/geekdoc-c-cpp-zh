# Numeric Operations

| Name | Description |
|---|---|
| iota | fill range with successive values |
| accumulate | accumulate values in range |
| adjacent_difference | compute adjacent difference of range |
| inner_product | compute inner product of range |
| partial_sum | compute partial sums of range |
| reduce | similar to accumulate except out of order |
| exclusive_scan | similar to partial_sum, excludes ith input element from ith sum |
| inclusive_scan | similar to partial_sum, includes ith input element in ith sum |
| transform_reduce | applies functor, then reduces out of order |
| transform_exclusive_scan | applies functor then, calculates exclusive scan |
| transform_inclusive_scan | applies functor, then calculates inclusive scan |