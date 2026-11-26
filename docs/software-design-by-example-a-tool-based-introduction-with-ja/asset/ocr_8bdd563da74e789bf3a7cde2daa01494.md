+   1. The output depends on the entire input: changing even a single byte results in a different hash code.

+   2. The outputs look like random numbers: they are unpredictable and evenly distributed (i.e., the odds of getting any specific hash code are the same).

It's easy to write a bad hash function, but very hard to write one that qualifies as cryptographic. We will therefore use a library to calculate 160-bit SHA-1 hashes for our files. These are not random enough to keep data secret from a patient, well-funded attacker, but that's not what we're using them for: we just want hashes that are random to make collision extremely unlikely.

# The Birthday Problem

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
console.log('SHA1 of ${text} is ${sha1sum}')
```