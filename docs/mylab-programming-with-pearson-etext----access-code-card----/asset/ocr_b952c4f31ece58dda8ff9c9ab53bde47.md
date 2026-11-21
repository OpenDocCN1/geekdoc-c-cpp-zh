# The declaration

```
bitset< size > b;
```

creates bitset b, in which every on of the size bits is initially 0 ("off").

# The statement

```
b.set( bitNumber );
```

sets bit bitNumber of bitset b "on." The expression b.set() sets all bits in b "on."

# The statement

```
b.reset( bitNumber );
```

sets bit bitNumber of bitset b "off." The expression b.reset() sets all bits in b "off."

# The statement

```
b.flip( bitNumber );
```

"flips" bit bitNumber of bitset b (e.g., if the bit is "on", flip sets it "off"). The expression b.flip() flips all bits in b.

# The statement

```
b[ bitNumber ];
```

returns a reference to the bit bitNumber of bitset b. Similarly, b.at( bitNumber );

performs range checking on bitNumber first. Then, if bitNumber is in range, at returns a reference to the bit. Otherwise, at throws an out_of_range exception.

# The statement

```
b.test( bitNumber );
```

performs range checking on bitNumber first. If bitNumber is in range, test returns true if the bit is on, false if it's off. Otherwise, test throws an out_of_range exception.

# The expression

```
b.size()
```

returns the number of bits in bitset b.

# The expression

```
b.count()
```

returns the number of bits that are set in bitset b.

# The expression

```
b.any()
```

returns true if any bit is set in bitset b.

# The expression

```
b.all()
```

returns true if all of the bits are set in bitset b.