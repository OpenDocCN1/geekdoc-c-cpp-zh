# Sparse storage

A sparse matrix is one in which most of the values are zero. Instead of storing them all, a program can use a map to store non-zero values and a lookup function to return zero for anything that isn't stored explicitly:

```
def sparseMatrixGet(matrix, row, col) => {
  return matrix.contains(row, col)
    ? matrix.get(row, col)
    : 0
}
```

The same technique can be used if most of the entries in a data table are missing. Write a function that creates a sparse table in which a random 5% of the values are non-zero and the other 95% are zero, then compare the memory requirements and performance of filter and select for this implementation versus those of row-wise and column-wise storage.

# Loading time

Modify the programs in this section to measure the time required to convert a data table from JSON or binary form back to a data structure.

# Saving fixed-width strings

To improve performance, databases often store fixed-width strings, i.e., they limit the length of the strings in a column to some fixed size and pad strings that are shorter than that.

+   1. Write a function that takes an array of strings and an integer width and creates an ArrayBuffer containing the strings padded to that width. The function should throw an exception if any of the strings are longer than the specified width.

+   2. Write another function that takes an ArrayBuffer as input and returns an array of strings. This function should remove the padding so that strings shorter than the fixed width are restored to their original form.

# Saving variable-width strings

Fixed-width storage is inefficient for large blocks of text such as contracts, novels, and resumes, since padding every document to the length of the longest will probably waste a lot of space. An alternative way to store these in binary is to save each entry as a (length, text) pair.

+   1. Write a function that takes a list of strings as input and returns an ArrayBuffer containing (length, text) pairs.

+   2. Write another function that takes such an ArrayBuffer and returns an array containing the original text.

+   3. Write tests with Mocha to confirm that your functions work correctly.