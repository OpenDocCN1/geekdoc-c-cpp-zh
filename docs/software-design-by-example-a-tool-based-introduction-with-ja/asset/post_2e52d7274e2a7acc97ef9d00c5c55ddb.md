
![](img/ef0b32257c91306664f4afb70f15ec6f_86_0.png)

Figure 6.5: How JavaScript uses tagged data structures to store objects.

The time needed for the row-major version is almost ten times greater than that needed for the column-major version; we assume that the redundant printing of the labels is mostly to blame, just as redundant storage of the labels was to blame for row-major's greater memory requirements.

If that diagnosis is correct, then a packed version of row-major storage ought to be faster. We save the column headers once, then copy the data values into an array of arrays and save that:

```
const asPackedJson = (table) => {
  const temp = {}
  temp.keys = Object.keys(table[0])
  temp.values = table.map(row => temp.keys.map(k => row[k]))
  return JSON.stringify(temp)
}
```

```
nRows: 10000
nCols: 30
packedRowStringTime: 29659
packedRowStringSize: 2974084
```

These results show that changing layout for storage is faster than turning the data structure we have into a string. Again, we assume this is because copying data takes less time than turning labels into strings over and over, but column-major storage is still the best approach.

## 6.4 Does binary storage improve performance?

Let's try one more strategy for storing our tables. JavaScript stores values in tagged data structures: some bits define the value's type while other bits store the value itself in a type-dependent way (Figure 6.5).

We can save space by keeping track of the types ourselves and just storing the bits that represent the values. JavaScript has an ArrayBuffer class for exactly this purpose. It stores any value we want as a set of bits; we then access those bits through a view that presents the data as a particular type, such as Boolean (one byte per value) or number (64 bits per number). As Figure 6.6 shows, we can mix different types of data in a single ArrayBuffer, but it's up to us to keep track of which bytes belong to which values.

To store a column-major table we will fill an ArrayBuffer with:

- 1. Two integers that hold the table's size (number of rows and number of columns).
- 2. A string with the column labels joined by newline characters. (We use newlines as a separator because we assume column labels can't contain them.)
- 3. The numbers themselves.

![](img/ef0b32257c91306664f4afb70f15ec6f_87_0.png)

Figure 6.6: Storing object values as bits with lookup information.

```
const asBinary = (table) => {
  const labels = Object.keys(table)
  const nCols = labels.length
  const nRows = table[labels[0]].length
  const dimensions = new Uint32Array(nCols, nRows)

  const allLabels = labels.join('\n')
  const encoder = new TextEncoder()
  const encodedLabels = encoder.encode(allLabels)

  const dataSize = sizeof(0) * nCols * nRows
  const totalSize =
    dimensions.byteLength + encodedLabels.byteLength + dataSize

  const buffer = new ArrayBuffer(totalSize)
  const result = new Uint8Array(buffer)
  result.set(dimensions, 0)
  result.set(encodedLabels, dimensions.byteLength)

  let current = dimensions.byteLength + encodedLabels.byteLength
  labels.forEach((label) => {
    const temp = new Float64Array(table[label])
    result.set(temp, current)
    current += temp.byteLength
  })

  return result
}
```

```
nRows: 10000
nCols: 30
packedColBinaryTime: 6074
packedColBinarySize: 24000268
```

Packing the data table saves time because copying bits is faster than turning numbers into characters, but it doesn't save as much space as expected. The reason is that double-precision numbers are 8 bytes long, but because we have chosen simple integer values for our tests, they can be represented by just 5 characters (which is 10 bytes). If we had "real" numbers the storage benefit would probably be more pronounced; once again, the result of our experiment depends on the test cases we choose.

## Engineering

If science is the use of the experimental method to investigate the world, engineering is the use of the experimental method to investigate and improve the things that people build. Good software designers collect and analyze data all the time to find out whether one website design works better than another [Kohavi2020] or to improve the performance of CPUs [Patterson2017]; a few simple experiments like these can sometimes save weeks or months of effort.

## 6.5 Exercises

### Varying filter behavior

How does our decision about which storage format is better change if we keep 1% of rows when filtering instead of one-third? What if we keep 90% of rows?

### Filtering by strings

Modify the comparison of filter and select to work with tables that contain columns of strings instead of columns of numbers and see how that changes performance. For testing, create random 4-letter strings using the characters A-Z and then filter by:

- an exact match,
- strings starting with a specific character, and
- strings that contain a specific character.

### Join performance

A join combines data from two tables based on matching keys. For example, if the two tables are:

| Key | Left |
|-----|------|
| A | a1 |
| B | b1 |
| C | c1 |

and:

| Key | Right |
|-----|-------|
| A | a2 |
| A | a3 |
| B | b2 |

then the join is:

| Key | Left | Right |
|-----|------|-------|
| A | a1 | a2 |
| A | a1 | a3 |
| B | b1 | b2 |

Write a test to compare the performance of row-wise vs. column-wise storage when joining two tables based on matching numeric keys. Does the answer depend on the fraction of keys that match?

### Join optimization

The simplest way to join two tables is to look for matching keys using a double loop. An alternative is to build an index for each table and then use it to construct matches. For example, suppose the tables are:

| Key | Left |
|-----|------|
| A | a1 |
| B | b1 |
| C | c1 |

and:

| Key | Right |
|-----|-------|
| A | a2 |
| A | a3 |
| B | b2 |

The first step is to create a Map showing where each key is found in the first table:

```
{A: [0], B: [1], C: [2]}
```

The second step is to create a similar Map for the second table:

```
{A: [0, 1], B: [2]}
```

We can then loop over the keys in one of the maps, look up values in the second map, and construct all of the matches.

Write a function that joins two tables this way. Is it faster or slower than using a double loop? How does the answer depend on the number of keys and the fraction that match?

### Flipping storage

Our tests showed that storing row-oriented tables as JSON is much slower than storing column-oriented tables. Write a test to determine whether converting a row-oriented table to a column-oriented table and then saving the latter is faster than saving the row-oriented table directly.

### Sparse storage

A sparse matrix is one in which most of the values are zero. Instead of storing them all, a program can use a map to store non-zero values and a lookup function to return zero for anything that isn't stored explicitly:

```
def sparseMatrixGet(matrix, row, col) => {
  return matrix.contains(row, col)
    ? matrix.get(row, col)
    : 0
}
```

The same technique can be used if most of the entries in a data table are missing. Write a function that creates a sparse table in which a random 5% of the values are non-zero and the other 95% are zero, then compare the memory requirements and performance of filter and select for this implementation versus those of row-wise and column-wise storage.

### Loading time

Modify the programs in this section to measure the time required to convert a data table from JSON or binary form back to a data structure.

### Saving fixed-width strings

To improve performance, databases often store fixed-width strings, i.e., they limit the length of the strings in a column to some fixed size and pad strings that are shorter than that.

- 1. Write a function that takes an array of strings and an integer width and creates an ArrayBuffer containing the strings padded to that width. The function should throw an exception if any of the strings are longer than the specified width.
- 2. Write another function that takes an ArrayBuffer as input and returns an array of strings. This function should remove the padding so that strings shorter than the fixed width are restored to their original form.

### Saving variable-width strings

Fixed-width storage is inefficient for large blocks of text such as contracts, novels, and resumes, since padding every document to the length of the longest will probably waste a lot of space. An alternative way to store these in binary is to save each entry as a (length, text) pair.

- 1. Write a function that takes a list of strings as input and returns an ArrayBuffer containing (length, text) pairs.
- 2. Write another function that takes such an ArrayBuffer and returns an array containing the original text.
- 3. Write tests with Mocha to confirm that your functions work correctly.
