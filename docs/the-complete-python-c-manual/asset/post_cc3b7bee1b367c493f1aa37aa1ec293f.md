
## Random Module

The random module is one you will likely come across many times in your Python programming lifetime; as the name suggests, it’s designed to create random numbers or letters. However, it’s not exactly random but it will suffice for most needs.

## RANDOM NUMBERS

There are numerous functions within the random module, which when applied can create some interesting and very useful Python programs.

### STEP 1

Just as with other modules you need to import random before you can use any of the functions we're going to look at in this tutorial. Let's begin by simply printing a random number from 1 to 5:

```python
import random
print(random.randint(0,5))
```

![](img/b81521b57a17d06e8550659ac0dc5b51_71_0.png)

### STEP 4

However, the random module isn't used exclusively for numbers. You can use it to select an entry from a list from random, and the list can contain anything:

```python
import random
random.choice(["Conan", "Valeria", "Belit"])
```

This will display one of the names of our adventurers at random, which is a great addition to a text adventure game.

![](img/b81521b57a17d06e8550659ac0dc5b51_71_1.png)

### STEP 2

In our example the number four was returned. However, enter the print function a few more times and it will display different integer values from the set of numbers given, zero to five. The overall effect, although pseudo-random, is adequate for the average programmer to utilise in their code.

![](img/b81521b57a17d06e8550659ac0dc5b51_71_2.png)

### STEP 5

You can extend the previous example somewhat by having random.choice() select from a list of mixed variables. For instance:

```python
import random
lst=["David", 44, "BDM Publications", 3245.23, "Pi", True, 3.14, "Python"]
rnd=random.choice(lst)
print(rnd)
```

![](img/b81521b57a17d06e8550659ac0dc5b51_71_3.png)

### STEP 3

For a bigger set of numbers, including floating point values, you can extend the range by using the multiplication sign:

```python
import random
print(random.random() *100)
```

Will display a floating point number between 0 and 100, to the tune of around fifteen decimal points.

![](img/b81521b57a17d06e8550659ac0dc5b51_71_4.png)

### STEP 6

Interestingly, you can also use a function within the random module to shuffle the items in the list, thus adding a little more randomness into the equation:

```python
random.shuffle(lst)
print(lst)
```

This way, you can keep shuffling the list before displaying a random item from it.

![](img/b81521b57a17d06e8550659ac0dc5b51_72_0.png)

### STEP 9

Let's use an example piece of code which flips a virtual coin ten thousand times and counts how many times it will land on heads or tails:

```python
import random
output={"Heads":0, "Tails":0}
coin=list(output.keys())
for i in range(10000):
 output[random.choice(coin)]+=1
print("Heads:", output["Heads"])
print("Tails:", output["Tails"])
```

![](img/b81521b57a17d06e8550659ac0dc5b51_72_1.png)

### STEP 7

Using shuffle, you can create an entirely random list of numbers. For example, within a given range:

```python
import random
lst=[[i] for i in range(20)]
random.shuffle(lst)
print(lst)
```

Keep shuffling the list and you can have a different selection of items from 0 to 20 every time.

![](img/b81521b57a17d06e8550659ac0dc5b51_72_2.png)

### STEP 10

Here's an interesting piece of code. Using a text file containing 466 thousand words, you can pluck a user generated number of words from the file (text file found at: www.github.com/dwyl/english-words):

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

![](img/b81521b57a17d06e8550659ac0dc5b51_72_3.png)

### STEP 8

You can also select a random number from a given range in steps, using the start, stop, step loop:

```python
import random
for i in range(10):
 print(random.randrange(0, 200, 7))
```

Results will vary but you get the general idea as to how it works.

![](img/b81521b57a17d06e8550659ac0dc5b51_72_4.png)

## Tkinter Module

While running your code from the command line, or even in the Shell, is perfectly fine, Python is capable of so much more. The Tkinter module enables the programmer to set up a Graphical User Interface to interact with the user, and it’s surprisingly powerful too.

### GETTING GUI

Tkinter is easy to use but there’s a lot more you can do with it. Let’s start by seeing how it works and getting some code into it. Before long you will discover just how powerful this module really is.

### STEP 1

Tkinter is usually built into Python 3. However, if it’s available when you enter: `import tkinter`, then you need to `pip install tkinter` from the command prompt. We can start to import modules differently than before, to save on typing and by importing all their contents: `import tkinter as tk` `from tkinter import *`

![](img/b81521b57a17d06e8550659ac0dc5b51_73_0.png)

### STEP 2

It’s not recommended to import everything from a module using the asterisk but it won’t do any harm normally. Let’s begin by creating a basic GUI window, enter: `wind=Tk()` This creates a small, basic window. There’s not much else to do at this point but click the X in the corner to close the window.

![](img/b81521b57a17d06e8550659ac0dc5b51_73_1.png)

### STEP 3

The ideal approach is to add mainloop() into the code to control the Tkinter event loop, but we’ll get to that soon. You’ve just created a Tkinter widget and there are several more we can play around with: `btn=Button()` `btn.pack()` `btn["text"]="Hello everyone!"` The first line focuses on the newly created window. Click back into the Shell and continue the other lines.

![](img/b81521b57a17d06e8550659ac0dc5b51_73_2.png)

### STEP 4

You can combine the above into a New File: `import tkinter as tk` `from tkinter import *` `btn=Button()` `btn.pack()` `btn["text"]="Hello everyone!"` Then add some button interactions: `def click():` `print("You just clicked me!")` `btn["command"]=click`

![](img/b81521b57a17d06e8550659ac0dc5b51_73_3.png)

### STEP 5

Save and execute the code from Step 4 and a window appears with 'Hello everyone!' inside. If you click the Hello everyone! button, the Shell will output the text 'You just clicked me!'. It's simple but shows you what can be achieved with a few lines of code.

![](img/b81521b57a17d06e8550659ac0dc5b51_74_0.png)

### STEP 6

You can also display both text and images within a Tkinter window. However, only GIF, PGM or PPM formats are supported. So find an image and convert it before using the code. Here's an example using the BDM Publishing logo:

```python
from tkinter import *

root = Tk()
logo = PhotoImage(file="/home/pi/Downloads/BDM_logo.gif")
w1 = Label(root, root.title("BDM Publications"),
           image=logo).pack(side="right")
content = """ From its humble beginnings in 2004,
the BDM brand quickly grew from a single publication
produced by a team of just two to one of the biggest
names in global bookazine publishing, for two simple
reasons. Our passion and commitment to deliver the
very best product each and every volume. While
the company has grown with a portfolio of over 250
publications delivered by our international staff,
the foundation that it has been built upon remains
the same, which is why we believe BDM isn't just
the first choice it's the only choice for the smart
consumer. """
w2 = Label(root,
           justify=LEFT,
           padx = 10,
           text=content).pack(side="left")

root.mainloop()
```

### STEP 7

The previous code is quite weighty, mostly due to the content variable holding a part of BDM's About page from the company website. You can obviously change the content, the root.title and the image to suit your needs.

![](img/b81521b57a17d06e8550659ac0dc5b51_74_1.png)

### STEP 8

You can create radio buttons too. Try:

```python
from tkinter import *

root = Tk()

v = IntVar()

Label(root, root.title("Options"), text="""Choose
a preferred language:""",
      justify = LEFT, padx = 20).pack()

Radiobutton(root,
            text="Python",
            padx = 20,
            variable=v,
            value=1).pack(anchor=W)

Radiobutton(root,
            text="C++",
            padx = 20,
            variable=v,
            value=2).pack(anchor=W)

mainloop()
```

### STEP 9

You can also create check boxes, with buttons and output to the Shell:

```python
from tkinter import *
root = Tk()

def var_states():
    print("Warrior: %d,\nMage: %d" % (var1.get(),
                                      var2.get()))

Label(root, root.title("Adventure Game"),
      text=">>>>>>>>>>>>Your adventure role<<<<<<<<<<<").grid(row=0, sticky=N)
var1 = IntVar()
Checkbutton(root, text="Warrior", variable=var1).grid(row=1, sticky=W)
var2 = IntVar()
Checkbutton(root, text="Mage", variable=var2).grid(row=2, sticky=W)
Button(root, text='Quit', command=root.destroy).grid(row=3, sticky=W, pady=4)
Button(root, text='Show', command=var_states).grid(row=3, sticky=E, pady=4)

mainloop()
```

### STEP 10

The code from Step 9 introduced some new geometry elements into Tkinter. Note the sticky=N, E and W arguments. These describe the locations of the check boxes and buttons (North, East, South and West). The row argument places them on separate rows. Have a play around and see what you get.

![](img/b81521b57a17d06e8550659ac0dc5b51_74_2.png)
