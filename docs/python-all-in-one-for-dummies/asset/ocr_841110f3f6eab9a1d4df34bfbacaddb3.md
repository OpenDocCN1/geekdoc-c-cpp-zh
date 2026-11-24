You can copy a set. However, because the set has no defined order, when you display the copy, its items may not be in the same order as the original set, as shown in this code and its output:

```
```
# Define a set named sample_set.
sample_set = {1.98, 89.9, 74.95, 2.5, 1, 16.3}
# Show the whole set
print(sample_set)
# Make a copy and show the copy.
ss2 = sample_set.copy()
print(ss2)
(1.98, 98.9, 2.5, 1, 74.95, 16.3)
(16.3, 1.98, 98.9, 2.5, 1, 74.95)
```
```

Figure 3-12 shows some sample code code and its output. The code creates a set named sample_set and then uses a variety of print() statements to output information. The following line displays the entire set on the screen:

```
```
print(sample_set)
```
```

```
```
# Define a set named sample_set.
# sample_set = {1.98, 89.9, 74.95, 2.5, 1, 16.3}
# Show the whole set
print(sample_set)
# Use len() to get the length of a set.
print(len(sample_set))
# Use in to determine if the set contains a value
print(74.95 in sample_set)
# The add() to add one item to a set.
# Use update() to add [a list] to a set.
sample_set.update([88, 123.45, 2.98])
print("sample_set offer add() and update()")
print(sample_set)
# Use remove() to set and print each item (right-aligned and formatted.
for price in sample_set:
    print("{:>10.2f}".format(price))

(1.98, 98.9, 2.5, 1, 74.95, 16.3)
6
True
Sample set after add() and :update():
(1.98, 89.9, 2.5, 1, 2.98, 74.95, 11.23, 16.3, 88, 123.45)
loop through set and print each item formatted.
98.90
1.98
2.50
1.00
2.98
16.30
74.95
11.23
88.00
123.45
```
```

# FIGURE 3-12: Playing about with Python sets.