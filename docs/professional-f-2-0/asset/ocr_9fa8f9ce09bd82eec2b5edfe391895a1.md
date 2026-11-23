| Operation | Description |
|---|---|
| `append seq1 seq2` | Creates a new sequence containing the elements of `seq1` and `seq2` (in that order) |
| `cache seq` | Creates a cached sequence with the same values in `seq`, but only requiring calculation/computation once |
| `cast seq` | Creates a sequence out of another sequence of the same type |
| `concat sseq` | Creates a single sequence consisting of all the elements in the sequence of sequences `sseq` |
| `delay fn` | Returns a sequence that is built by `fn` (which is expected to take unit and return a sequence) every time an `IEnumerator` for the sequence is requested |
| `distinct seq` | Creates a sequence consisting of all the unique elements of the given sequence `seq` |
| `empty<t>` | Returns an empty list of the given type `t` |
| `head seq` | Returns the head (first element) of `seq` |
| `initInfinite fn` | Creates a sequence that uses `fn` (which takes an int `i`) to generate the desired i'th element of the sequence |
| `isEmpty seq` | Returns true if `seq` is empty |
| `length seq` | Returns the length of `seq` |
| `nth seq i` | Returns the i'th element from the sequence `seq` |
| `ofArray ar` | Converts the array `ar` into a sequence |
| `ofList lst` | Converts the list `lst` to a sequence |
| `readonly seq` | Creates a new sequence that delegates to the passed sequence `seq`; this ensures that `seq` cannot be mutated or modified by a type cast |
| `singleton obj` | Creates a sequence consisting of the single object `obj` |
| `skip n seq` | Creates a sequence out of the items of sequence `seq`, skipping the first n items |
| `skipWhile fn seq` | Creates a sequence out of the items of sequence `seq`, skipping items if `fn` returns true for a given item |
| `take n seq` | Creates a sequence out of the first n items of the sequence `seq` |
| `takeWhile fn seq` | Creates a sequence out of the items of the sequence `seq` only if `fn` returns true for a given item |
| `toArray seq` | Creates an array from the sequence `seq` |
| `toList seq` | Creates a list from the sequence `seq` |
| `truncate n seq` | Returns a sequence consisting of no more than n items from the sequence `seq` |
| `windowed n seq` | Returns a sequence of "sliding windows" of the sequence `seq` as a sequence of arrays of n size |