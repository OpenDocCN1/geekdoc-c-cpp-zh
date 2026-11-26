
## Mock objects

A mock object is a simplified replacement for part of a program whose behavior is easier to control and predict than the thing it is replacing. For example, we may want to test that our program does the right thing if an error occurs while reading a file. To do this, we write a function that wraps fs.readFileSync:

```
const mockReadFileSync = (filename, encoding = 'utf-8') => {
  return fs.readFileSync(filename, encoding)
}
```

and then modify it so that it throws an exception under our control. For example, if we define MOCK_READ_FILE_CONTROL like this:

```
const MOCK_READ_FILE_CONTROL = [false, false, true, false, true]
```

then the third and fifth calls to mockReadFileSync throw an exception instead of reading data, as do any calls after the fifth. Write this function.

## Setup and teardown

Testing frameworks often allow programmers to specify a setup function that is to be run before each test and a corresponding teardown function that is to be run after each test. (setup usually re-creates complicated test fixtures, while teardown functions are sometimes needed to clean up after tests, e.g., to close database connections or delete temporary files.) Modify the testing framework in this chapter so that if a file of tests contains something like this:

```
const createFixtures = () => {
  ... do something...
}
```

```
hope.setup(createFixtures)
```

then the function createFixtures will be called exactly once before each test in that file. Add a similar way to create a teardown function with hope.teardown.

## Multiple tests

Add a method hope.multiTest that allows users to specify multiple test cases for a function at once. For example, this:

```
hope.multiTest('check all of these', functionToTest, [
  ['arg1a', 'arg1b', 'result1'],
  ['arg2a', 'arg2b', 'result2'],
  ['arg3a', 'arg3b', 'result3']
])
```

should be equivalent to this:

```
hope.test('check all of these 0',
  () => assert(functionToTest('arg1a', 'arg1b') == 'result1')
)
hope.test('check all of these 1',
  () => assert(functionToTest('arg2a', 'arg2b') == 'result2')
)
hope.test('check all of these 2',
  () => assert(functionToTest('arg3a', 'arg3b') == 'result3')
)
```

## Assertions for sets and maps

- 1. Write functions assertSetEqual and assertMapEqual that check whether two instances of Set or two instances of Map are equal.

- 2. Write a function assertArraySame that checks whether two arrays have the same elements, even if those elements are in different orders.

## Testing promises

Modify the unit testing framework to handle async functions, so that:

```
hope.test('delayed test', async () => { ... })
```

does the right thing. (Note that you can use typeof to determine whether the object given to hope.test is a function or a promise.)

![](img/ef0b32257c91306664f4afb70f15ec6f_62_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## File Backup

Terms defined: Application Programming Interface, collision, comma-separated values, Coordinated Universal Time, cryptographic hash function, data migration, handler, hash code, hash function, JavaScript Object Notation, mock object, pipe, race condition, SHA-1 hash, stream, streaming API, Time of check/time of use, timestamp, version control system

Now that we can test software, we have something worth saving. A version control system like Git keeps track of changes to files so that we can recover old versions if we want to. Its core is a way to archive files that:

- 1. records which versions of which files existed at the same time (so that we can go back to a consistent previous state), and
- 2. stores any particular version of a file only once, so that we don't waste disk space.

In this chapter we will build a tool for doing both tasks. It won't do everything Git does: in particular, it won't let us create and merge branches. If you would like to know how that works, please see Mary Rose Cook's excellent Gitlet project.

### 5.1 How can we uniquely identify files?

To avoid storing redundant copies of files, we need a way to tell when two files contain the same data. We can't rely on names because files can be renamed or moved over time; we could compare the files byte-by-byte, but a quicker way is to use a hash function that turns arbitrary data into a fixed-length string of bits (Figure 5.1).

A hash function always produces the same hash code for a given input. A cryptographic hash function has two extra properties:

![](img/ef0b32257c91306664f4afb70f15ec6f_63_0.png)

Figure 5.1: How hash functions speed up lookup.

- 1. The output depends on the entire input: changing even a single byte results in a different hash code.

- 2. The outputs look like random numbers: they are unpredictable and evenly distributed (i.e., the odds of getting any specific hash code are the same).

It's easy to write a bad hash function, but very hard to write one that qualifies as cryptographic. We will therefore use a library to calculate 160-bit SHA-1 hashes for our files. These are not random enough to keep data secret from a patient, well-funded attacker, but that's not what we're using them for: we just want hashes that are random to make collision extremely unlikely.

### The Birthday Problem

The odds that two people share a birthday are 1/365 (ignoring February 29). The odds that they _don't_ are therefore 364/365. When we add a third person, the odds that they don't share a birthday with either of the preceding two people are 363/365, so the overall odds that nobody shares a birthday are (365/365)×(364/365)×(363/365). If we keep calculating, there's a 50% chance of two people sharing a birthday in a group of just 23 people, and a 99.9% chance with 70 people.

We can use the same math to calculate how many files we need to hash before there's a 50% chance of a collision. Instead of 365, we use 2^160 (the number of values that are 160 bits long), and after checking Wikipedia and doing a few calculations with Wolfram Alpha, we calculate that we would need to have approximately 10^24 files in order to have a 50% chance of a collision. We're willing to take that risk.

Node's crypto module provides tools to create a SHA-1 hash. To use them, we create an object that keeps track of the current state of the hashing calculations, tell it how we want to encode (or represent) the hash value, and then feed it some bytes. When we are done, we call its .end method and then use its .read method to get the final result:

```
import crypto from 'crypto'

// create a SHA1 hasher
const hash = crypto.createHash('sha1')

// encode as hex (rather than binary)
hash.setEncoding('hex')

// send it some text
const text = process.argv[2]
hash.write(text)

// signal end of text
hash.end()

// display the result
const sha1sum = hash.read()
console.log(`SHA1 of ${text} is ${sha1sum}`)
```

```
node hash-text.js something
```

```
SHA1 of "something" is 1af17e73721dbe0c40011b82ed4b1ba7db3e3c29
```

Hashing a file instead of a fixed string is straightforward: we just read the file's contents and pass those characters to the hashing object:

```
import fs from 'fs'
import crypto from 'crypto'

const filename = process.argv[2]
const data = fs.readFileSync(filename, 'utf-8')

const hash = crypto.createHash('sha1').setEncoding('hex')
hash.write(data)
hash.end()
const shasum = hash.read()

console.log(`SHA1 of "${filename}" is ${shasum}`)
```

```
node hash-file.js hash-file.js
```

```
SHA1 of "hash-file.js" is c54c8ee3e576770d29ae20d073568e5a5c49eac0
```

However, it is more efficient to process the file as a stream:

```
import fs from 'fs'
import crypto from 'crypto'

const filename = process.argv[2]
const hash = crypto.createHash('sha1').setEncoding('hex')
fs.createReadStream(filename).pipe(hash)
hash.on('finish', () => {
  const final = hash.read()
  console.log('final', final)
})
console.log('program ends')
```

```
node hash-stream.js hash-stream.js
```

```
program ends
final d49e6c231e243860dace2dbf5284b5121062b60e
```

This kind of interface is called a **streaming API** because it is designed to process a stream of data one chunk at a time rather than requiring all of the data to be in memory at once. Many applications use streams so that programs don't have to read entire (possibly large) files into memory.

To start, this program asks the `fs` library to create a reading stream for a file and to **pipe** the data from that stream to the hashing object (Figure 5.2). It then tells the hashing object what to do when there is no more data by providing a **handler** for the "finish" event. This is called asynchronously: as the output shows, the main program ends before the task handling the end of data is scheduled and run. Most programs also provide a handler for "data" events to do something with each block of data as it comes in; the `hash` object in our program does that for us.
