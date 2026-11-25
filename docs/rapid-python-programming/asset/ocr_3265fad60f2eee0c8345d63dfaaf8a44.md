# Figure 0.2:
foodb.py

![](bbox=[0.121, 0.149, 0.252, 0.34])

When you run this code you will notice a slight difference in appearance.
There is a 'Listbox' inside the root window. The 'listbox.pack()' packs 'listbox'
inside the root window to appear. All we need to do now is loop the list into
'listbox.pack()'.

```
#foodc.py
from Tkinter import *
root=Tk()
listb=Listbox(root)
listb.pack()
list=['milk', 'cheese', 'fruit', 'chicken']
for item in list:
    listb.insert(END, item)
print list
root.mainloop()
```

# Figure 0.3:
foodc.py