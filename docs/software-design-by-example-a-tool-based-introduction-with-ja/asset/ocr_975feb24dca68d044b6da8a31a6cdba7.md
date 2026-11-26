and right.txt contains:

```
write
some
code
```

then:

```
node file-diff.js left.txt right.txt
```

would print:

```
2 code
1 people
* some
* write
2 where
```

where 1, 2, and * show whether lines are in only the first or second file or are in both. Note that the order of the lines in the file doesn't matter.

Hint: you may want to use the Set class to store lines.

# Trace file loading

Suppose we are loading a YAML configuration file using the promisified version of the `fs` library. In what order do the print statements in this test program appear and why?

```
import fs from 'fs-extra-promise'
import yaml from 'js-yaml'

const test = async () => {
  const raw = await fs.readFileAsync('config.yml', 'utf-8')
  console.log('inside test, raw text', raw)
  const cooked = yaml.safeLoad(raw)
  console.log('inside test, cooked configuration', cooked)
  return cooked
}

const result = test()
console.log('outside test, result is', result.constructor.name)
result.then(something => console.log('outside test we have', something))
```

# Any and all

+   1. Add a method `Pledge.any` that takes an array of pledges and as soon as one of the pledges in the array resolves, returns a single promise that resolves with the value from that pledge.

+   2. Add another method `Pledge.all` that takes an array of pledges and returns a single promise that resolves to an array containing the final values of all of those pledges.

This article<sup>6</sup> may be helpful.