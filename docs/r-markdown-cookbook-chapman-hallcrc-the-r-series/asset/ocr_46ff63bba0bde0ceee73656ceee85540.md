```
Now we actually evaluate it:

:::{r, chunk-one, eval=TRUE}
```

We used the chunk label “chunk-one” twice in the above example, and the second chunk just reuses code from the first chunk.

We recommend that you do not use this method to run a code chunk more than once to generate plots (or other files), because plot files created from a later chunk may overwrite files from a previous chunk. It is okay if only one of such chunks uses the chunk option eval = TRUE, and all other chunks use eval = FALSE.

# 14.1.3 Use reference labels (*)

The chunk option ref.label takes a vector of chunk labels to retrieve the content of these chunks. For example, the code chunk with the label chunk-a is the combination of chunk-c and chunk-b below:

```
:::{r chunk-a, ref.label=c('chunk-c', 'chunk-b')}

:::{r chunk-b}
# this is the chunk b
1 + 1

:::{r chunk-c}
# this is the chunk c
2 + 2
```

In other words, chunk-a is essentially this:

```
:::{r chunk-a}
# this is the chunk c
2 + 2
# this is the chunk b
1 + 1
```