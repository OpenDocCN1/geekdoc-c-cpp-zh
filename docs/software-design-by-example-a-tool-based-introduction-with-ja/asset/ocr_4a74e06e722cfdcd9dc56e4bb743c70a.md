The functions that actually do the measurements use the microtime library to get microsecond level timing because JavaScript's Date only gives us millisecond-level resolution. We use object-sizeof to estimate how much memory our structures require; we also call process.memoryUsage() and look at the heapUsed value to see how much memory Node is using while the program runs, but that may be affected by garbage collection and a host of other factors outside our control.

```
const memory = (func, ...params) => {
  const before = process.memoryUsage()
  const result = func(...params)
  const after = process.memoryUsage()
  const heap = after.heapUsed - before.heapUsed
  const size = sizeof(result)
  return [result, size, heap]
}
```

```
const time = (func, ...params) => {
  const before = microtime.now()
  func(...params)
  const after = microtime.now()
  return after - before
}
```

```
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
nColas: 3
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
nColas: 30
filterPerSelect: 3
rowSize: 7020000
rowHeap: 18392064
colSize: 2400465
colHeap: 34736800
rowFilterTime: 2929
```