# 35. Will it be replaced? Yes/No?

# Explanation:

Trigraph sequences are replaced within string literals. After processing, the trigraph processor outputs:

```
```c
main()
{
printf("Will it be replaced?\Yes/No?");
}
```
```

The processed code on execution outputs the above-mentioned result.

# 36. Compilation error "Unterminated string or character constant"

# Explanation:

String literals cannot span multiple lines in this way.

# 37. Hello Readers!!

# Explanation:

> > Backward Reference: Refer to the explanation given in Section 8.3.2.

During phase 2 of translation, the physical source lines in

```
```c
main()
{
printf("Hello \\
Readers!!");
}
```
```

are spliced to form the following logical source lines:

```
```c
main()
{
printf("Hello Readers!!");
}
```
```

Logical source lines are processed by the compiler. Hence, on execution, Hello Readers!! is the output.

# 38. Hello Readers!!

# Explanation:

> > Backward Reference: Refer to the explanation given in Section 8.3.

During phase 6 of translation, adjacent string literal constants are concatenated.

# 39. Hello Readers!!

# Explanation:

> > Backward Reference: Refer to the explanation given in Section 8.3.