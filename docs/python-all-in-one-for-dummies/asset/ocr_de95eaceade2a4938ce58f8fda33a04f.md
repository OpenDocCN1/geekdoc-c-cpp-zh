This line displays 6 because the set has six items:

```
print(len(sample_set))
```

And the following line displays True because the number 74.95 is in sample_set:

```
print(74.95 in sample_set)
```

Comments in the code describe what the rest of the lines do. Note this command inside the loop near end of the code:

```
print(f'{price:6.2f}')
```

Each number is neatly formatted with two digits, because the code uses the f-string `:.2f`, which right aligns each number with two digits after the decimal point.

Lists and tuples are two of the most commonly used Python data structures. Sets don't seem to get as much play as the other two, but it's good to know about them. A fourth — and widely used — Python data structure is the dictionary, which you learn about in the next chapter.