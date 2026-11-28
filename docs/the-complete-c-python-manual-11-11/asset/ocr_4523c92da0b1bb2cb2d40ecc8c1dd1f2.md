# STEP 5 Adding to a dictionary is easy too. You can include value items like:

```
```python
phonebook["David"] = "9987 654 321"
```
```

![](bbox=[0.06, 0.22, 0.48, 0.38])

# STEP 8 Next, you need to define the user inputs and for their phone variables: one for the person's name, the other for their phone number (let's keep it simple to avoid lengthy Python code):

```
```python
name=input("Enter name: ")
number=int(input("Enter phone number: "))
```
```

![](bbox=[0.51, 0.22, 0.94, 0.38])

# STEP 6 You can also remove items from a dictionary by issuing the del command followed by the item's key; the value will be removed as well, since both work as a pair of data items:

```
```python
del phonebook["David"]
```
```

![](bbox=[0.06, 0.51, 0.48, 0.66])

# STEP 9 Note we've kept the number as an integer instead of an integer or a string, even though the value can be both variables to string. Now you need to add the user's inputted variables to the newly created blank dictionary. Using the same process as in Step 5, you can enter:

```
```python
phonebook[name] = number
```
```

![](bbox=[0.51, 0.51, 0.94, 0.66])

# STEP 7 Taking this step further, how about creating a key and value items? Create a new Editor instance and start by coding in a new, blank dictionary:

```
```python
phonebook={}
```
```

![](bbox=[0.06, 0.78, 0.48, 0.93])

# STEP 10 Now when you save and execute the code, Python those entries into the phonebook dictionary, which you can test by entering into the Shell:

```
```
phonebook
phonebook["David"]
```
```

If the number needs to contain spaces you need to make it a string, so remove the int part of the input.

![](bbox=[0.51, 0.83, 0.94, 0.93])