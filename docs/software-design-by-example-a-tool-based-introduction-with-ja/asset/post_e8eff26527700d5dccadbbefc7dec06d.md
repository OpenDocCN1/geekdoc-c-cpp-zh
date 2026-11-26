
![](img/ef0b32257c91306664f4afb70f15ec6f_81_0.png)

Figure 6.3: Operations on row-major data tables.

keep. We expect filtering to be relatively fast, since it is recycling rows, while selecting should be relatively slow because we have to construct a new set of arrays (Figure 6.3).

```javascript
const rowFilter = (table, func) => {
  return table.filter(row => func(row))
}
```

```javascript
const rowSelect = (table, tokeep) => {
  return table.map(row => {
    const newRow = {}
    tokeep.forEach((label) => {
      newRow[label] = row[label]
    })
    return newRow
  })
}
```

Now let's do the same for column-major storage. Building the object that holds the columns is straightforward:

```javascript
export const buildCols = (nRows, labels) => {
  const result = {}
  labels.forEach(label => {
    result[label] = []
    for (let iR = 0; iR < nRows; iR += 1) {
      result[label].push(iR)
    }
  })
  return result
}
```

Filtering is more complex because the values in each row are scattered across several arrays, but selecting is just a matter of recycling the arrays we want in the new table. We expect selecting to be relatively fast, since only the references to the columns need to be copied, but filtering will be relatively slow since we are constructing multiple new arrays (Figure 6.4). Note that this code assumes there is a column called `label_1` that it can look to to find out how many rows there are in the table. This would be a horrible thing to put into production, but is good enough for some simple performance testing.

![](img/ef0b32257c91306664f4afb70f15ec6f_82_0.png)

Figure 6.4: Operations on column-major data tables.

```javascript
const colFilter = (table, func) => {
  const result = {}
  const labels = Object.keys(table)
  labels.forEach(label => {
    result[label] = []
  })
  for (let iR = 0; iR < table.label_1.length; iR += 1) {
    if (func(table, iR)) {
      labels.forEach(label => {
        result[label].push(table[label][iR])
      })
    }
  }
  return result
}
```

```javascript
const colSelect = (table, toKeep) => {
  const result = {}
  toKeep.forEach(label => {
    result[label] = table[label]
  })
  return result
}
```

### Not quite polymorphic

Our tests would be simpler to write if the two versions of filter and select took exactly the same parameters, but the row-testing functions for filter are different because of the differences in the ways the tables are stored. We could force them to be the same by (for example) packing the values for each row into the column-major implementation into a temporary object and passing that to the same filtering function we used for the row-major implementation, but that extra work would bias the performance comparison in row-major's favor.

## 6.2 How can we test the performance of our implementations?

Now that we have our tables and operations, we can build a **test harness** to run those operations on data tables of varying sizes. We arbitrarily decide to keep half of the columns and one-third of the rows; these ratios will affect our decision about which is better, so if we were doing this for a real application we would test what happens as these fractions vary. And as we said earlier, the relative performance will also depend on how many filters we do for each select; our balance should be based on data from whatever application we intend to support.

Our performance measurement program looks like this:

```javascript
const RANGE = 3

const main = () => {
  const nRows = parseInt(process.argv[2])
  const nCols = parseInt(process.argv[3])
  const filterPerSelect = parseFloat(process.argv[4])

  const labels = [...Array(nCols)].keys().map(i => `label_${i + 1}`)
  const someLabels = labels.slice(0, Math.floor(labels.length / 2))
  assert(someLabels.length > 0,
    'Must have some labels for select (array too short)')

  const [rowTable, rowSize, rowHeap] = memory(buildRows, nRows, labels)
  const [colTable, colSize, colHeap] = memory(buildCols, nRows, labels)

  const rowFilterTime =
    time(rowFilter, rowTable,
      row => ((row.label_1 % RANGE) == 0))
  const rowSelectTime =
    time(rowSelect, rowTable, someLabels)
  const colFilterTime =
    time(colFilter, colTable,
      (table, iR) => (table.label_1[iR] % RANGE) == 0))
  const colSelectTime =
    time(colSelect, colTable, someLabels)

  const ratio = calculateRatio(filterPerSelect,
    rowFilterTime, rowSelectTime,
    colFilterTime, colSelectTime)

  const result = {
    nRows,
    nCols,
    filterPerSelect,
    rowSize,
    rowHeap,
    colSize,
    colHeap,
    rowFilterTime,
    rowSelectTime,
    colFilterTime,
    colSelectTime,
    ratio
  }
  console.log(yaml.safeDump(result))
}
```

The functions that actually do the measurements use the microtime library to get microsecond level timing because JavaScript's Date only gives us millisecond-level resolution. We use object-sizeof to estimate how much memory our structures require; we also call process.memoryUsage() and look at the heapUsed value to see how much memory Node is using while the program runs, but that may be affected by garbage collection and a host of other factors outside our control.

```javascript
const memory = (func, ...params) => {
  const before = process.memoryUsage()
  const result = func(...params)
  const after = process.memoryUsage()
  const heap = after.heapUsed - before.heapUsed
  const size = sizeof(result)
  return [result, size, heap]
}
```

```javascript
const time = (func, ...params) => {
  const before = microtime.now()
  func(...params)
  const after = microtime.now()
  return after - before
}
```

```javascript
const calculateRatio = (f2S, rFilterT, rSelectT, cFilterT, cSelectT) => {
  return ((f2S * rFilterT) + rSelectT) / ((f2S * cFilterT) + cSelectT)
}
```

Let's run our program for a table with 100 rows and 3 columns and a 3:1 ratio of filter to select:

```
node table-performance.js 100 3 3
```

```
nRows: 100
nCols: 3
filterPerSelect: 3
rowSize: 6600
rowHeap: 26512
colSize: 2442
colHeap: 8536
rowFilterTime: 75
rowSelectTime: 111
colFilterTime: 137
colSelectTime: 48
Ratio: 0.7320261437908496
```

What if we increase the table size to 10,000 rows by 30 columns with the same 3:1 filter/select ratio?

```
nRows: 10000
nCols: 30
filterPerSelect: 3
rowSize: 7020000
rowHeap: 18392064
colSize: 2400465
colHeap: 34736800
rowFilterTime: 2929
```

| value | 100-03-03 | 10000-30-03 | 10000-30-10 |
|---|---|---|---|
| nRows | 100 | 10000 | 10000 |
| nCols | 3 | 30 | 30 |
| filterPerSelect | 3 | 3 | 10 |
| rowFilterTime | 75 | 2929 | 2376 |
| rowSelectTime | 111 | 15863 | 15566 |
| colFilterTime | 137 | 4529 | 4380 |
| colSelectTime | 48 | 104 | 90 |

Table 6.1: Relative performance of operations on row-major and column-major data tables.

```
rowSelectTime: 15863
colFilterTime: 4529
colSelectTime: 104
ratio: 1.8004628522386969
```

And what if we keep the table size the same but use a 10:1 filter/select ratio?

```
nRows: 10000
nCols: 30
filterPerSelect: 10
rowSize: 7020000
rowHeap: 18287160
colSize: 2400462
colHeap: -3645056
rowFilterTime: 2376
rowSelectTime: 15566
colFilterTime: 4380
colSelectTime: 90
ratio: 0.9860127591706539
```

The results in Table 6.1 show that column-major storage is better. It uses less memory (presumably because column labels aren't duplicated once per row) and the time required to construct new objects when doing select with row-major storage outweighs cost of appending to arrays when doing filter with column-major storage. Unfortunately, the code for column-major storage is a little more complicated to write, which is a cost that doesn't show up in experiments.

## 6.3 What is the most efficient way to save a table?

Data is valuable, so we are going to store data tables in files of some kind. If one storage scheme is much more efficient than another and we are reading or writing frequently, that could change our mind about which implementation to pick.

Two simple text-based schemes are row-oriented and column-oriented JSON—basically, just printing the data structures we have. Let's run the 10,000×30 test:

```
nRows: 10000
nCols: 30
rowStringSize: 57342
rowStringSize: 9393402
colStringSize: 13267
colStringSize: 2924164
```
