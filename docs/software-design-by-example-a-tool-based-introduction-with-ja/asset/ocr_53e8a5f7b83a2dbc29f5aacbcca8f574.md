![](bbox=[0.17, 0.06, 0.83, 0.24])

# Figure 6.4: Operations on column-major data tables.

```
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

```
const colSelect = (table, toKeep) => {
  const result = {}
  toKeep.forEach(label => {
    result[label] = table[label]
  })
  return result
}
```

# Not quite polymorphic

Our tests would be simpler to write if the two versions of filter and select took exactly the same parameters, but the row-testing functions for filter are different because of the differences in the ways the tables are stored. We could force them to be the same by (for example) packing the values for each row into the column-major implementation into a temporary object and passing that to the same filtering function we used for the row-major implementation, but that extra work would bias the performance comparison in row-major's favor.