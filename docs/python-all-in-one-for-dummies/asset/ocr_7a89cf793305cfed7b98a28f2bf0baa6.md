You can use .count() to see how many times an item appears in a tuple. For example:

```
print(prices.count(4.95))
```

You can use in to see whether a value exists in a tuple, as in the following sample code:

```
print(4.95 in prices)
```

This returns True if the tuple contains 4.95 or False if it doesn't.

If an item exists in the tuple, you can get its index number. You'll get an error, though, if the item doesn't exist in the tuple. You can use in first to see whether the item exists before checking for its index number, and then you can return some nonsense value such as -1 if it doesn't exist, as in this code:

```
look_for = 12345
if look_for in prices:
    position = prices.index(look_for)
else:
    position = -1
print(position)
```

You can loop through the items in a tuple and display them in any format you want by using format strings. For example, this code displays each item with a leading dollar sign and two digits for the pennies:

```
# Loop through and display each item in the tuple.
for price in prices:
    print(f"${price:.2f}")
```

The output from running this code with the sample tuple follows:

```
$29.95
$9.98
$4.95
$79.98
$2.95
```

You can't change the value of an item in a tuple using this kind of syntax:

```
prices[1] = 234.56
```