it to the output list. When we see the *, we take that Lit token off the tail of the output list and replace it with an Any token that has the Lit token as its child.

+   3. Our next thought experiment is /(ab)/. We don't know how long the group is going to be when we see the (, so we put the parenthesis onto the output as a marker. We then add the Lit tokens for the a and b until we see the ), at which point we pull tokens off the end of the output list until we get back to the ( marker. When we find it, we put everything we have temporarily collected into a Group token and append it to the output list. This algorithm automatically handles /(a)/ and /(a(b)c)/.

+   4. What about /a|b/? We append a Lit token for a, get the | and—and we're stuck, because we don't yet have the next token we need to finish building the Alt.

One way to solve this problem is to check if the thing on the top of the stack is waiting to combine each time we append a new token. However, this doesn't handle /a|b*/ properly. The pattern is supposed to mean "one a or any number of b's, but the check-and-combine strategy will turn it into the equivalent of /(ab)*/."

A better (i.e., correct) solution is to leave some partially-completed tokens in the output and compress them later (Figure 8.2). If our input is the pattern /a|b/, we can:

+   1. Append a Lit token for a.

+   2. When we see |, make that Lit token the left child of the Alt and append that without filling in the right child.

+   3. Append the Lit token for b.

+   4. After all tokens have been handled, look for partially-completed Alt tokens and make whatever comes after them their right child.

Again, this automatically handles patterns like /(ab)|c*(de)/.

It's time to turn these ideas into code. The main structure of our parser is:

```
import assert from 'assert'
import tokenize from './tokenizer.js'
const parse = (text) => {
  const result = []
  const allTokens = tokenize(text)
  for (let i = 0; i < allTokens.length; i += 1) {
    const token = allTokens[i]
    const last = i === allTokens.length - 1
    handle(result, token, last)
  }
  return compress(result)
}
export default parse
```

We handle tokens case-by-case (with a few assertions to check that patterns are well formed):

```
const handle = (result, token, last) => {
  if (token.kind === 'Lit') {
    result.push(token)
  } else if (token.kind === 'Start') {
```