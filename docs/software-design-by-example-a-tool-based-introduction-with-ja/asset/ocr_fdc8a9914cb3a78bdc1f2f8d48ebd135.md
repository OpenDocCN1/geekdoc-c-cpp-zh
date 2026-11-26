![](bbox=[0.26, 0.05, 0.73, 0.2])

Figure 7.3: Using nested objects to match regular expressions.

indicating that matching failed. We can then combine these objects to match complex patterns (Figure 7.3).

The first step in implementing this is to write test cases, which forces us to define the syntax we are going to support

```
import Alt from './regex-alt.js';
import Any from './regex-any.js';
import End from './regex-end.js';
import Lit from './regex-lit.js';
import Seq from './regex-seq.js';
import Start from './regex-start.js';

const main = () => {
  const tests = [
    ['a', 'a', true, Lit('a')],
    ['a', 'ab', false, Lit('b')],
    ['a', 'ab', true, Lit('a')],
    ['b', 'ab', true, Lit('b')],
    ['ab', 'ab', true, Seq(Lit('a'), Lit('b'))],
    ['ba', 'ab', false, Seq(Lit('b'), Lit('a'))],
    ['ab', 'ba', false, Lit('ab')],
    ['*a', 'ab', true, Seq(Start(), Lit('a'))],
    ['*b', 'ab', false, Seq(Start(), Lit('b'))],
    ['ab', 'ab', false, Seq(Lit('a'), End())],
    ['a*', 'ba', true, Seq(Alt(Lit('a'), End()))],
    ['a*', 'b', true, Any('a')],
    ['*a', 'bac', true, Any('a')],
    ['abc', 'ac', true, Seq(Lit('a'), Any('b'), Lit('c'))],
    ['abc', 'abc', true, Seq(Lit('a'), Any('b'), Lit('c'))],
    ['abc', 'abbc', true, Seq(Lit('a'), Any('b'), Lit('c'))],
    ['abc', 'abbc', false, Seq(Lit('a'), Any('b'), Lit('c'))],
    ['abcd', 'xbaby', true, Alt(Lit('ab'), Lit('cd'))],
    ['abcd', 'xbaby', true, Alt(Lit('ab'), Lit('cd'))],
    ['a(b|c)d', 'abady', true,
     Seq(Lit('a'), Alt(Lit('b'), Lit('c')), Lit('d'))],
    Seq(Lit('a'), Alt(Lit('b'), Lit('c')), Lit('d'))],
    ['a(b|c)d', 'abady', false,
     Seq(Lit('a'), Alt(Lit('b'), Lit('c')), Lit('c')), Lit('d'))]
  ];
  tests.forEach(([pattern, text, expected, matcher]) => {
    const actual = matcher.match(text);
    const result = (actual === expected) ? 'pass' : 'fail';
    console.log(`*${pattern}* X *${text}*: ${result}`)
  })
}
main()
```