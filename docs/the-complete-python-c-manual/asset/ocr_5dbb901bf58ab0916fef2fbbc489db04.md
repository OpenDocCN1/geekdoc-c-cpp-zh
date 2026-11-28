# STEP 6

Interestingly, you can also use a function within the random module to shuffle the items in the list, thus adding a little more randomness into the equation:

```
```python
random.shuffle(lst)
print(lst)
```
```

This way, you can keep shuffling the list before displaying a random item from it.

![](bbox=[0.062, 0.252, 0.482, 0.392])

# STEP 9

Let's use an example piece of code which flips a virtual coin ten thousand times and counts how many times it will land on heads or tails:

```
```python
import random
output={"Heads":0, "Tails":0}
coin=list(output.keys())
for i in range(10000):
 output[random.choice(coin)]+=1
print("Heads:", output["Heads"])
print("Tails:", output["Tails"])
```
```

![](bbox=[0.502, 0.292, 0.932, 0.452])

# STEP 7

Using shuffle, you can create an entirely random list of numbers. For example, within a given range:

```
```python
import random
lst=[[i] for i in range(20)]
random.shuffle(lst)
print(lst)
```
```

Keep shuffling the list and you can have a different selection of items from 0 to 20 every time.

![](bbox=[0.062, 0.542, 0.482, 0.672])

# STEP 10

Here's an interesting piece of code. Using a text file containing 466 thousand words, you can pluck a user generated number of words from the file (text file found at: www.github.com/dwyl/english-words):

```
```python
import random
print(">>>>>>>>>>>>Random Word Finder<<<<<<<<<<<")
print("\nUsing a 466K English word text file I can pick any words at random.\n")
wds=int(input("\nHow many words shall I choose?"))
with open("/home/pi/Downloads/words.txt", "rt") as f:
 words = f.readlines()
 words = [w.rstrip() for w in words]
print("---------------------------------------")
for w in random.sample(words, wds):
 print(w)
print("---------------------------------------")
```
```

![](bbox=[0.502, 0.762, 0.932, 0.942])

# STEP 8

You can also select a random number from a given range in steps, using the start, stop, step loop:

```
```python
import random
for i in range(10):
 print(random.randrange(0, 200, 7))
```
```

Results will vary but you get the general idea as to how it works.

![](bbox=[0.062, 0.792, 0.482, 0.942])