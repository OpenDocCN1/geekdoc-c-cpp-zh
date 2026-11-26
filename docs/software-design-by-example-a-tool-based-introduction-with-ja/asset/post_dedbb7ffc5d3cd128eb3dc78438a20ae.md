
![](img/ef0b32257c91306664f4afb70f15ec6f_66_0.png)

Figure 5.2: Processing files as streams of chunks.

![](img/ef0b32257c91306664f4afb70f15ec6f_66_1.png)

Figure 5.3: Organization of backup file storage.

### 5.2 How can we back up files?

Many files only change occasionally after they're created, or not at all. It would be wasteful for a version control system to make copies each time the user wanted to save a snapshot of a project, so instead our tool will copy each unique file to something like `abcd1234.bck`, where `abcd1234` is a hash of the file's contents. It will then store a data structure that records the filenames and hash keys for each snapshot. The hash keys tell it which unique files are part of the snapshot, while the filenames tell us what each file's contents were called when the snapshot was made (since files can be moved or renamed). To restore a particular snapshot, all we have to do is copy the saved `.bck` files back to where they were (Figure 5.3).

We can build the tools we need to do this using promises (Chapter 3). The main function creates a promise that uses the asynchronous version of `glob` to find files and then:

- 1. checks that entries in the list are actually files;
- 2. reads each file into memory; and
- 3. calculates hashes for those files.

```javascript
import fs from 'fs-extra-promise'
import glob from 'glob-promise'
import crypto from 'crypto'

const hashExisting = (rootDir) => {
  const pattern = `${rootDir}/**/*`;
  return new Promise((resolve, reject) => {
    glob(pattern, {})
    .then(matches => Promise.all(
        matches.map(path => statPath(path)))
    .then(pairs => pairs.filter(
        ([path, stat]) => stat.isFile()))
    .then(pairs => Promise.all(
        pairs.map(([path, stat]) => readPath(path))))
    .then(pairs => Promise.all(
        pairs.map(([path, content]) => hashPath(path, content))))
    .then(pairs => resolve(pairs))
    .catch(err => reject(err))
  })
}
```

This function uses Promise.all to wait for the operations on all of the files in the list to complete before going on to the next step. A different design would combine stat, read, and hash into a single step so that each file would be handled independently and use one Promise.all at the end to bring them all together.

The first two helper functions that hashExisting relies on wrap asynchronous operation in promises:

```javascript
const statPath = (path) => {
    return new Promise((resolve, reject) => {
        fs.statAsync(path)
        .then(stat => resolve([path, stat]))
        .catch(err => reject(err))
    })
}

const readPath = (path) => {
    return new Promise((resolve, reject) => {
        fs.readFileAsync(path, 'utf-8')
        .then(content => resolve([path, content]))
        .catch(err => reject(err))
    })
}
```

The final helper function calculates the hash synchronously, but we can use Promise.all to wait on those operations finishing anyway:

```javascript
const hashPath = (path, content) => {
    const hasher = crypto.createHash('sha1').setEncoding('hex')
    hasher.write(content)
    hasher.end()
    return [path, hasher.read()]
}
```

Let's try running it:

```javascript
import hashExisting from './hash-existing-promise.js'

const root = process.argv[2]
hashExisting(root).then(pairs => pairs.forEach(
    ([path, hash]) => console.log(path, hash)
))
```

```bash
node run-hash-existing-promise.js . | fgrep -v test/ | fgrep -v '""'
```

```
./backup.js 11422489e11be3d8ff76278503457665f6152ebe
./check-existing-files.js 6b6933fc79792e9a204171040e0f8b530ec3f4f
./figures-hash-function.pdf 0b82ef3e799e5ae2b3b003c8010262f2f8170e
./figures/hash-function.svg 563996575d581f20e93e9547fabad189d0773
./figures/mock-fs.pdf 0b3bba4469e1222e63bc9d77c18c8b4fc7cf22
...
./x-from-to.md fd0f3b576042dc5000209ffdccc3c42f275d
./x-io-streams.md f1b4d8f7785c5b7b2f1e29585e2a28401cde1a
./x-json-manifests.md 223e04e167acfcd6481b76ba1287b90234c9e22
./x-mock-hashes.md 580edfc0b8e6acaf4370037002a1e0e97af8d2
./x-pre-commit.md b7d945af4554cf0f64b7087e735417bee8b33eef
```

The code we have written is clearer than it would be with callbacks (try rewriting it if you don't believe this) but the layer of promises around everything still obscures its meaning. The same operations are easier to read when written using async and await:

```javascript
const statPath = async (path) => {
  const stat = await fs.statAsync(path)
  return [path, stat]
}

const readPath = async (path) => {
  const content = await fs.readFileAsync(path, 'utf-8')
  return [path, content]
}

const hashPath = (path, content) => {
  const hasher = crypto.createHash('sha1').setEncoding('hex')
  hasher.write(content)
  hasher.end()
  return [path, hasher.read()]
}

const hashExisting = async (rootDir) => {
  const pattern = `${rootDir}/**/*`
  const options = {}
  const matches = await glob(pattern, options)
  const stats = await Promise.all(matches.map(path => statPath(path)))
  const files = stats.filter(([path, stat]) => stat.isFile())
  const contents = await Promise.all(
    files.map(([path, stat]) => readPath(path)))
  const hashes = contents.map(
    ([path, content]) => hashPath(path, content))
  return hashes
}
```

This version creates and resolves exactly the same promises as the previous one, but those promises are created for us automatically by Node. To check that it works, let's run it for the same input files:

```javascript
import hashExisting from './hash-existing-async.js'

const root = process.argv[2]
hashExisting(root).then(
  pairs => pairs.forEach(([path, hash]) => console.log(path, hash)))
```

```bash
node run-hash-existing-async.js . | fgrep -v test/ | fgrep -v ''
```

```
./backup.js 11422489e11be3b8df76278503457665f615e2be
./check-existing-files.js 6b6933fc79e92a9e20a4171040e0f8b530ec3f4f
./figures-hash-function.pdf 0b2e8e3799e9a5e2b3100b38c0102e2f2f8170e
./figures/hash-function.svg 563996575d581f20e9e395e47faba4d189d0773
./figures/mock-fs.pdf 0b3bba4e694122e653bc9d777c18c8d4b7f7c2f2
...
./x-from-to.md fd063b576042dfc0050029ffddccc3c42f2e75d
./x-io-streams.md f1b44d8f7785c57b2f1e29585e2a284101cde1a
./x-json-manifests.md 223e4e4167ac4cd64481b76ba1287b90234c5e22
./x-mock-hashes.md 580edfc0cb8eacaf43700307002a1e0e097af8d2
./x-pre-commit.md b7d945af4554fc0f64b708e735417bee8b33eef
```

### 5.3 How can we track which files have already been backed up?

The second part of our backup tool keeps track of which files have and haven't been backed up already. It stores backups in a directory that contains backup files like `abcd1234.bck` and files describing the contents of particular snapshots. The latter are named `sssssssss.csv`, where `sssssssss` is the **UTC timestamp** of the backup's creation and the `.csv` extension indicates that the file is formatted as **comma-separated values**. (We could store these files as **JSON**, but CSV is easier for people to read.)

> **Time of check/time of use**
>
> Our naming convention for index files will fail if we try to create more than one backup per second. This might seem very unlikely, but many faults and security holes are the result of programmers assuming things weren't going to happen.
>
> We could try to avoid this problem by using a two-part naming scheme `ssssssss-a.csv`, `ssssssss-b.csv`, and so on, but this leads to a **race condition** called **time of check/time of use**. If two users run the backup tool at the same time, they will both see that there isn't a file (yet) with the current timestamp, so they will both try to create the first one.

```javascript
import glob from 'glob-promise'
import path from 'path'

const findNew = async (rootDir, pathHashPairs) => {
  const hashToPath = pathHashPairs.reduce((obj, [path, hash]) => {
    obj[hash] = path
    return obj
  }, {})

  const pattern = `${rootDir}/*.bck`
  const options = {}
  const existingFiles = await glob(pattern, options)

  existingFiles.forEach((filename) => {
    const stripped = path.basename(filename).replace(/\.bck$/, '')
    delete hashToPath[stripped]
  })
}
```
