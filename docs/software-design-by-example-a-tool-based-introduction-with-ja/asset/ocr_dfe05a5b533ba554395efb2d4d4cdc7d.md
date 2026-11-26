![](bbox=[0.1, 0.05, 0.9, 0.26])

3. Finally, if we want to use a library function that relies on callbacks, we have to convert it to use promises. Doing this is called **promisification** (because programmers will rarely pass up an opportunity to add a bit of jargon to the world), and most functions in Node have already been promisified.

# 3.5 How can we build tools with promises?

Promises may seem more complex than callbacks right now, but that’s because we’re looking at how they work rather than at how to use them. To explore the latter subject, let’s use promises to build a program to count the number of lines in a set of files. A few moments of search on NPM² turns up a promisified version of fs-extra called fs-extra-promise, so we will rely on it for file operations.

Our first step is to count the lines in a single file:

```
import fs from 'fs-extra-promise'
const filename = process.argv[2]
fs.readFileAsync(filename, { encoding: 'utf-8' })
  .then(data => {
    const length = data.split('\n').length - 1
    console.log('${filename}: ${length}')
  })
  .catch(err => {
    console.error(err.message)
  })
```

```
node count-lines-single-file.js count-lines-single-file.js
```

```
count-lines-single-file.js: 12
```

5 https://www.npmjs.com/