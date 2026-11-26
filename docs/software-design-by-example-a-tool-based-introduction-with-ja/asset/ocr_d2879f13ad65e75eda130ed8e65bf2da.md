```
{ value: 'third', done: false }
{ value: undefined, done: true }
```

![](bbox=[0.22, 0.135, 0.78, 0.485])

Figure 14.3: Finding nodes in the tree using the Iterator pattern.

As another example, this generator takes a string and produces its vowels one by one:

```
function * getVowels (text) {
  for (const char of text) {
    if ('AEIOUaeiou'.includes(char)) {
      yield char
    }
  }
}

const test = 'this is a test'
const gen = getVowels(test)
let current = gen.next()
while (!current.done) {
  console.log(current.value)
  current = gen.next()
}
```

```
i
i
a
a
```