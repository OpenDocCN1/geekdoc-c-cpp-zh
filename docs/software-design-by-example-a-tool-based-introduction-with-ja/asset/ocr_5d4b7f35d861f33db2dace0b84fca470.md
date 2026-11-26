```
const create = (left, right, rest = null) => {
    return new RegexAlt(left, right, rest)
}

export default create
```

To match a repetition, we figure out the maximum number of matches that might be left, then count down until something succeeds. (We start with the maximum because matching is supposed to be greedy.) Each non-empty repetition matches at least one character, so the number of remaining characters is the maximum number of matches worth trying.

```
import RegexBase from './regex-base.js'

class RegexAny extends RegexBase {
 constructor(child, rest) {
   super(rest)
   this.child = child
 }

 _match (text, start) {
   const maxPossible = text.length - start
   for (let num = maxPossible; num >= 0; num -= 1) {
     const afterMany = this._matchMany(text, start, num)
     if (afterMany !== undefined) {
       return afterMany
     }
   }
   return undefined
 }

 _matchMany (text, start, num) {
   for (let i = 0; i < num; i += 1) {
     start = this.child._match(text, start)
     if (start === undefined) {
       return undefined
     }
   }

   if (this.rest !== null) {
     return this.rest._match(text, start)
   }
   return start
 }
}

const create = (child, rest = null) => {
  return new RegexAny(child, rest)
}

export default create
```

With these classes in place, our tests all pass:

```
"a" X "a": pass
"b" X "a": pass
"a" X "ab": pass
"b" X "ab": pass
"ab" X "ab": pass
"ba" X "ab": pass
"ab" X "ba": pass
"a" X "ab": pass
"-a" X "ab": pass
```