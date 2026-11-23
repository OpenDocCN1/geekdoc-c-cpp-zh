The repeats described in the previous list are called *greedy* because they find the longest match while still matching the remainder of the regular expression. To make them *non-greedy*, a `?` can be added behind the repeat, as in `*?`, `+?`, `??`, and `{...}?`. A non-greedy repetition repeats its pattern as few times as possible while still matching the remainder of the regular expression.

For example, the following table shows a greedy and a non-greedy regular expression, and the resulting submatches when running them on the input sequence `aaabbb`.

| REGULAR EXPRESSION | SUBMATCHES |
|---|---|
| Greedy: `(a+) (ab)* (b+)` | `"aaa" "" "bbb"` |
| Non-greedy: `(a+?) (ab)* (b+)` | `"aa" "ab" "bb"` |

# Precedence

Just as with mathematical formulas, it’s important to know the precedence of regular expression elements. Precedence is as follows:

+   - Elements like `a` are the basic building blocks of a regular expression.
+   - Quantifiers like `+`, `*`, `?`, and `{ ... }` bind tightly to the element on the left; for example, `b+`.
+   - Concatenation like `ab+c` bind after quantifiers.
+   - Alternation like `|` binds last.

For example, take the regular expression `ab+c|d`. This matches `abc`, `abbc`, `abbbc`, and so on, and also `d`. Parentheses can be used to change these precedence rules. For example, `ab+ (c|d)` matches `abc`, `abbc`, `abbbc`, ..., `abd`, `abdd`, `abddd`, and so on. However, by using parentheses you also mark it as a subexpression or capture group. It is possible to change the precedence rules without creating new capture groups by using `(?:...)`. For example, `ab+ (?:c|d)` matches the same as the preceding `ab+ (c|d)` but does not create an additional capture group.

# Character Set Matches

Instead of having to write `(a|b|c|...|z)`, which is clumsy and introduces a capture group, a special syntax for specifying sets of characters or ranges of characters is available. In addition, a “not” form of the match is also available. A *character set* is specified between square brackets, and allows you to write `[c1,...cn]`, which matches any of the characters `c1`, `c2`, ..., or `cn`. For example, `[abc]` matches any character `a`, `b`, or `c`. If the first character is `^`, it means “any but”:

+   - `ab[cde]` matches `abc`, `abd`, and `abe`.
+   - `ab[^cde]` matches `abf`, `abp`, and so on but not `abc`, `abd`, and `abe`.

If you need to match the `^`, `[`, or `]` characters themselves, you need to escape them; for example, `[\^[\]]` matches the characters `[`, `^`, or `]`.

If you want to specify all the letters, you could use a character set like `[abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ]`; however, this is clumsy and doing this several times is awkward, especially if you make a typo and omit one of the letters accidentally. There are two solutions to this.