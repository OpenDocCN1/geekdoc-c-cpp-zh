list, hence the square brackets. In general, it's very much like the Python data structures we've already worked with, so hopefully you can understand it without too much head-scratching.

Here's a program that reads this 'data.json' file, returning the price of the first item in the data (bearing in mind that we count from zero with items, so the first item is the SNES):

```
LISTING 94:

```python
import json
with open("data.json", "r") as myfile:
    mydata = json.load(myfile)
print(mydata[0]["price"])
```
Get value for 'price' dictionary key from item zero
```

Line 6 does all the magic here: we use multiple sets of square brackets to narrow down our data. The first tells Python to look at the first item (item zero) in the data, and the second tells it to get the value for 'price' key in that item. But let's try a more practical example – how about a program that asks the user to enter an ID, and then prints the details for the item accordingly?

```
LISTING 95:

```python
import json
with open("data.json", "r") as myfile:
    mydata = json.load(myfile)
id_to_find = int(input("Enter an item ID: "))
result = [myitem for myitem in mydata if myitem["id"] == id_to_find]
if len(result) > 0:
    print("Name:", result[0]["Name"])
print("Price:", result[0]["price"])
print("Games:", end=" ")
for games in result[0]["games"]:
    print(games, end=" ")
print()
else:
    print("Not found!")
```
```

![](bbox=[0.046, 0.543, 0.93, 0.933])