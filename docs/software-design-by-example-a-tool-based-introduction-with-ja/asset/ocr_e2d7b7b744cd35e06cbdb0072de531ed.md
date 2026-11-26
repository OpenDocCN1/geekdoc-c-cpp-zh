```
      second(first())
      ~~~~~~~~~~~~~~
const first = () => {
  return { left: 'LEFT',
           right: 'RIGHT' }
}

const second = (left, right) => {
  // left == 'LEFT'
  // right == 'RIGHT'
}
```

# Figure 3.5: Creating temporary objects with named fields to carry values forward.

```
import glob from 'glob-promise'
import fs from 'fs-extra-promise'

const main = (arcDir) => {
  glob('${arcDir}/**/*.*')
    .then(files => Promise.all(files.map(f => lineCount(f))))
    .then(counts => counts.forEach(
      c => console.log('${c.lines}: ${c.name}') ))
    .catch(err => console.log(err.message))
}

const lineCount = (filename) => {
  return new Promise((resolve, reject) => {
    fs.readFileAsync(filename, { encoding: 'utf-8' })
      .then(data => resolve({
        name: filename,
        lines: data.split('\n').length - 1
      }))
      .catch(err => reject(err))
  })
}

const arcDir = process.argv[2]
main(arcDir)
```

As in Chapter 2, this works until we run into a directory whose name name matches *.*, which we do when counting the lines in the contents of `node_modules`. The solution once again is to use `stat` to check if something is a file or not before trying to read it. And since `stat` returns an object that doesn't include the file's name, we create another temporary object to pass information down the chain of `then`s.

```
import glob from 'glob-promise'
import fs from 'fs-extra-promise'

const main = (arcDir) => {
  glob('${arcDir}/**/*.*')
    .then(files => Promise.all(files.map(f => statPair(f))))
    .then(files => files.filter(pair => pair.stat.isFile()))
    .then(files => files.map(pair => pair.filename))
    .then(files => Promise.all(files.map(f => lineCount(f))))
    .then(counts => counts.forEach(
      c => console.log('${c.lines}: ${c.name}') ))
    .catch(err => console.log(err.message))
}

const statPair = (filename) => {
  return new Promise((resolve, reject) => {
    fs.statAsync(filename)
```