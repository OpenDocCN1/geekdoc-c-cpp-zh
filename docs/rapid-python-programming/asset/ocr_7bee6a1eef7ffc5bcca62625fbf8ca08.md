```
```python
print "Default option if none listed", x
```
```

The results are:

+   - *x is less then 4 x is 3*
+   - *x is less then 4 and greater than 2, x= 3*
+   - *Item 3 - true value 3*

Standard iteration:

```
```python
for i in [1,2,3,4,5]:
    print "Iteration #", i
```
```

results:

+   - *Iteration # 1*
+   - *Iteration # 2*
+   - *Iteration # 3*
+   - *Iteration # 4*
+   - *Iteration # 5*

Iterate a range:

```
```python
for i in range(5):
    print i # note this prints up to 4
```
```

results:

+   - *0*
+   - *1*
+   - *2*
+   - *3*
+   - *4*

Notice that it went from 0 to 4. You can change where it starts by setting an additional parameter range(1,5) so it will start with 1 and end with 4.

```
```python
while (x< 10):
    print "The while iteration is.", x
    x=x+1
```
```

The results are: x initialize as **3**

+   - *while iteration is. 3*
+   - *while iteration is. 4*
+   - *while iteration is. 5*
+   - *while iteration is. 6*
+   - *while iteration is. 7*