```
const wrapped = fixture.wrap()
wrapped.place(0, 0)
assert.deepStrictEqual(
  wrapped.report(),
  [
    ['row', 0, 0, 2, 2,
      ['col', 0, 0, 2, 2,
        ['row', 0, 0, 2, 1,
          ['block', 0, 0, 2, 1]
        ],
        ['row', 0, 1, 2, 2,
          ['block', 0, 1, 2, 2]
        ]
      ]
    ]
  ]
})
})
```

```
> stjs@0.1.0 test /u/stjs
> mocha #/test/test-*.js "-g" "wraps blocks"

wraps blocks
✓ wraps a single unit block
✓ wraps a large block
✓ wrap a row of two blocks that fit on one row
✓ wraps a column of two blocks
✓ wrap a grid of rows of columns that all fit on their row
✓ wraps a row of two blocks that do not fit on one row
✓ wrap multiple blocks that do not fit on one row

7 passing (10ms)
```

# The Liskov Substitution Principle

We are able to re-use tests like this because of the Liskov Substitution Principle, which states that it should be possible to replace objects in a program with objects of derived classes without breaking anything. In order to satisfy this principle, new code must handle the same set of inputs as the old code, though it may be able to process more inputs as well. Conversely, its output must be a subset of what the old code produced so that whatever is downstream from it won't be surprised. Thinking in these terms leads to a methodology called design by contract.

# 11.5 What subset of CSS will we support?

It's finally time to style pages that contain text. Our final subset of HTML has rows, columns, and text blocks as before. Each text block has one or more lines of text; the number of lines determines the block's height and the length of the longest line determines its width.