![](bbox=[0.362, 0.091, 0.64, 0.299])

The above are the building blocks for our program. An entry widget, a button widget, and a list box widget.

```
```python
#ent1.py
from Tkinter import *
root=Tk()
root.geometry('200x210+350+70')
ent=Entry(root,bg='white')
#ent.pack()
ent.pack(anchor=W)
button=Button(root, text='press me', command='')
#button.pack()
button.pack(pady=20, anchor=E)
listb=Listbox(root,bg='blue')
listb.pack()
root.mainloop()
```
```

Figure 0.20:
ent1.py