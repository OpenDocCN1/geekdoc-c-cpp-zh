```
```python
counter = 65
while counter < 91:
    print(str(counter) + "=" + chr(counter))
    counter += 1
print('all done')

65=A
66=B
67=C
68=D
69=E
70=F
71=G
72=H
73=I
74=J
75=K
76=L
77=M
78=N
79=O
80=P
81=Q
82=R
83=S
84=T
85=U
86=V
87=W
88=X
89=Y
90=Z
all done
```
```

FIGURE 2-11: Looping while counter is less than 91.

```
```python
In [1]: counter = 65
   ...: while counter < 91:
   ...:     print(str(counter) + "=" + chr(counter))
   ...:     counter += 1
   ...: print('all done')

65=A
66=A
65=A
66=A
65=A
66=A
65=A
66=A
65=A
66=A
65=A
66=A
65=A
66=A
65=A
66=A
65=A
66=A
65=A
66=A
```
```

FIGURE 2-12: An infinite while loop.