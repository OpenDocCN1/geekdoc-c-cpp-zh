
} else {
 const next = names[0]
 const rest = names.slice(1)
 for (const version in manifest[next]) {
 config[next] = version
 recurse(manifest, rest, config, result)
 }
 }
 }
export default sweep

The simplest way to find configurations is to sweep over all possibilities. For debugging purposes, our function prints possibilities as it goes:

```
const allows = (manifest, config) => {
 for (const {leftN, leftV} of Object.entries(config)) {
 const requirements = manifest[leftN][leftV]
 for (const {rightN, rightV} of Object.entries(requirements)) {
 if (!(rightVAll.includes(config[rightN]))) {
 const title = configStr(config)
 const missing = config[rightN]
 console.log(`${title} § ${leftN}/${leftV} ${rightN}/${missing}`)
 return false
 }
 }
 }
 console.log(configStr(config))
 return true
}
```

If we run this program on the two-package example shown earlier, we get this output:

```
node driver.js ./sweep.js double-chained.json
```

```
{(X: Y:1):
{(X: Y:1) Ø X/1 Y/2
{(X: Y:2) Ø X/2 Y/1
{(X: Y:2)}
{X:2 Y:3 Z:1} Ø Y/3 Z/1
{X:2 Y:3 Z:2} Ø Y/3 Z/2
{X:2 Y:3 Z:3} Ø X/2 Z/3
```

When we run it on our triple-package example, we get this:

```
node driver.js ./sweep.js triple.json
```

```
{(X: Y: Y: Z:1) Ø Y/1 Z/1
{(X: Y: Y: Z:2) Ø X/1 Z/2
{(X: Y: Y: Z:3) Ø X/1 Z/3
{(X: Y: Y: Z:1) Ø Y/2 Z/1
{(X: Y: Y: Z:2) Ø X/1 Z/2
{(X: Y: Y: Z:3) Ø X/1 Z/3
{(X: Y: Y: Z:1) Ø Y/3 Z/1
{(X: Y: Y: Z:2) Ø X/1 Z/2
{(X: Y: Y: Z:3) Ø X/1 Z/3
{(X: Y: Y: Z:1) Ø Y/1 Z/1
{(X: Y: Y: Z:2) Ø X/2 Y/1
{(X: Y: Y: Z:3) Ø X/2 Y/1
{(X: Y: Y: Z:1) Ø Y/2 Z/1
{(X: Y: Y: Z:2) Ø X/2 Y/1
{(X: Y: Y: Z:3) Ø X/2 Y/1
{(X: Y: Y: Z:1) Ø Y/3 Z/1
{(X: Y: Y: Z:2) Ø X/2 Y/1
{(X: Y: Y: Z:3) Ø X/2 Y/1
```

This works, but it is doing a lot of unnecessary work. If we sort the output by the case that caught the exclusion, it turns out that 9 of the 17 exclusions are redundant rediscovery of a previously known problem (Table 18.3).

| Excluded | X | Y | Z |
| :--- | :--- | :--- | :--- |
| X/1 - Y/3 | 1 | 3 | 1 |
| ... | 1 | 3 | 2 |
| ... | 1 | 3 | 3 |
| X/1 - Z/2 | 1 | 1 | 2 |
| ... | 1 | 2 | 2 |
| X/1 - Z/3 | 1 | 1 | 3 |
| ... | 1 | 2 | 3 |
| X/2 - Y/1 | 2 | 1 | 1 |
| ... | 2 | 1 | 2 |
| ... | 2 | 1 | 3 |
| X/2 - Z/3 | 2 | 2 | 3 |
| ... | 2 | 3 | 3 |
| Y/1 - Z/1 | 1 | 1 | 1 |
| Y/2 - Z/1 | 1 | 2 | 1 |
| ... | 2 | 2 | 1 |
| Y/3 - Z/1 | 2 | 3 | 1 |
| ... | 2 | 3 | 2 |
| ... | 2 | 2 | 2 |

Table 18.3: Package exclusions.

## 18.4 How can we do less work?

We can make this more efficient by pruning the search tree as we go along (Figure 18.2). After all, if we know that X and Y are incompatible, there is no need to check Z as well.

This version of the program collects possible solutions and displays them at the end. It only keeps checking a partial solution if what it has found so far looks good:

```
import configStr from './config-str.js'

const prune = (manifest) => {
  const names = Object.keys(manifest)
  const result = []
  recurse(manifest, names, {}, result)
  for (const config of result) {
    console.log(configStr(config))
  }
}

const recurse = (manifest, names, config, result) => {
  if (names.length === 0) {
    result.push({ ...config })
  }
```

![](img/ef0b32257c91306664f4afb70f15ec6f_265_0.png)

### Figure 18.2: Pruning options in the search tree to reduce work.

```
} else {
const next = names[0]
const rest = names.slice(1)
for (const version in manifest[next]) {
config[next] = version
if (compatible(manifest, config)) {
recurse(manifest, rest, config, result)
}
delete config[next]
}
}
}

const report = (config, leftN, leftV, rightN, rightV) => {
const title = configStr(config)
console.log(`=${title} @{${leftN}} ${leftV} ${rightN} ${rightV}`)
}
export default prune
```

The compatible function checks to see if adding something will leave us with a consistent configuration:

```
const compatible = (manifest, config) => {
for (const [leftN, leftV] of Object.entries(config)) {
const leftR = manifest[leftN][leftV]
for (const [rightN, rightV] of Object.entries(config)) {
if ((rightN in leftR) && (leftR[rightN].includes(rightV))) {
return false
}
}
}
rightN = manifest[rightN][rightV]
if ((leftN in rightR) && ((rightR[leftN].includes(leftV)))) {
report(config, leftN, leftV, rightN, rightV)
return false
}
}
return true
}
```

Checking as we go gets us from 18 complete solutions to 11. One is workable and two are incomplete—they represent 6 possible complete solutions that we didn't need to finish:

```
{(X: 1 Y: 1 Z: 1) Ø Y/1 Z/1
(X: 1 Y: 1 Z: 2) Ø X/1 Z/2
(X: 1 Y: 1 Z: 3) Ø X/1 Z/3
(X: 1 Y: 2 Z: 1) Ø Y/2 Z/1
(X: 1 Y: 2 Z: 2) Ø X/1 Z/2
(X: 1 Y: 2 Z: 3) Ø X/1 Z/3
(X: 1 Y: 3 Z: 1) Ø Y/3 Z/1
(X: 1 Y: 3 Z: 2) Ø X/2 Z/1
(X: 2 Y: 1 Z: 1) Ø Y/1 Z/1
(X: 2 Y: 1 Z: 2) Ø X/2 Z/1
(X: 2 Y: 1 Z: 3) Ø X/2 Z/3
(X: 2 Y: 2 Z: 1) Ø Y/3 Z/2
(X: 2 Y: 2 Z: 2) Ø X/2 Z/3
(X: 2 Y: 2 Z: 3) Ø X/2 Z/3
(X: 2 Y: 2 Z: 2)}
```

Another way to look at the work is the number of steps in the search. The full search had 18×3 = 54 steps. Pruning leaves us with (12×3) + (2×2) = 40 steps so we have eliminated roughly 1/4 of the work.

What if we searched in the reverse order?

```
import configStr from './config-str.js';

// [reverse]
const reverse = (manifest) => {
  const names = Object.keys(manifest)
  names.reverse()
  const result = {}
  manifest.forEach((name, i) => {
    for (const config of result) {
      console.log(configStr(config))
    }
  })
}
// [/reverse]

const recurse = (manifest, names, config, result) => {
  if (names.length === 0) {
    result.push({ ...config })
  } else {
    const next = names[0]
    const rest = names.slice(1)
    for (const version in manifest[next]) {
      config[next] = version
      if (compatible(manifest, config)) {
        recurse(manifest, rest, config, result)
      }
      delete config[next]
    }
  }
}

const compatible = (manifest, config) => {
  for (const [leftN, leftV] of Object.entries(config)) {
    const leftR = manifest[leftN][leftV]
    for (const [rightN, rightV] of Object.entries(config)) {
      if ((rightN in leftR) && ((leftR[rightN].includes(rightV)))) {
        report(config, leftN, leftV, rightN, rightV)
        return false
      }
    }
  }
  const rightR = manifest[rightN][rightV]
  if ((leftN in rightR) && ((rightR[leftN].includes(leftV)))) {
    report(config, leftN, leftV, rightN, rightV)
    return false
  }
}
return true
}

const report = (config, leftN, leftV, rightN, rightV) => {
  const title = configStr(config)
  console.log(`@${title} @ ${leftN}/${leftV} ${rightN}/${rightV}`)
}

export default reverse
```

```
{Z:1 Y:1} @ Z/1 Y/1
{Z:1 Y:2} @ Z/1 Y/2
{Z:1 Y:3} @ Z/1 Y/3
{Z:2 Y:1 X:1} @ Z/2 X/1
{Z:2 Y:1 X:2} @ Y/1 X/2
{Z:2 Y:2 X:1} @ Z/2 X/1
{Z:2 Y:2 X:2} @ Z/2 X/1
{Z:3 Y:1} @ Z/3 Y/1
{Z:3 Y:2 X:1} @ Z/3 X/1
{Z:3 Y:2 X:2} @ Z/3 X/2
{Z:3 Y:3 X:1} @ Z/3 X/1
{Z:3 Y:3 X:2} @ Z/3 X/2
{Z:2 Y:2 X:2}
```

Now we have (8x3) + (5x2) = 34 steps, i.e., we have eliminated roughly 1/3 of the work. That may not seem like a big difference, but if we go five levels deep at the same rate, it cuts the work in half. There are lots of **heuristics** for searching trees; none are guaranteed to give better performance in every case, but most give better performance in most cases.

> ### What research is for
> 
> SAT solvers are like regular expression libraries and random number generators: it is the work of many lifetimes to create ones that are both fast and correct. A lot of computer science researchers devote their careers to highly-specialized topics like this. The debates often seem esoteric to outsiders, and most ideas turn out to be dead ends, but even small improvements in fundamental tools can have a profound impact.

## 18.5 Exercises

### Comparing semantic versions

Write a function that takes an array of semantic version specifiers and sorts them in ascending order. Remember that 2.1 is greater than 1.99.

### Parsing semantic versions

Using the techniques of Chapter 8, write a parser for a subset of the semantic versioning specification⁶.

### Using scoring functions

Many different combinations of package versions can be mutually compatible. One way to decide which actual combination to install is to create a scoring function that measures how good or bad a particular combination is. For example, a function could measure the “distance” between two versions as:

```
const score = (X, Y) => {
if (X.major != Y.major) {
return 100 * abs(X.major - Y.major)
} else if (X.minor != Y.minor) {
return 10 * abs(X.minor - Y.minor)
} else {
return abs(X.patch - Y.patch)
}
}
```

- 1. Implement a working version of this function and use it to measure the total distance between the set of packages found by the solver and the set containing the most recent version of each package.

- 2. Explain why this doesn’t actually solve the original problem.

### Using full semantic versions

Modify the constraint solver to use full semantic versions instead of single digits.

### Regular releases

Some packages release new versions on a regular cycle, e.g., Version 2021.1 is released on March 1 of 2021, Version 2021.2 is released on September 1 of that year, version 2022.1 is released on March 1 of the following year, and so on.

- 1. How does this make package management easier?

- 2. How does it make it more difficult?

⁶https://semver.org/
