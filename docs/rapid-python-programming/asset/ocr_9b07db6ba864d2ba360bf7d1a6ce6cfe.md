```
```python
print i
blah.close()
```
```

results:

I am learning python  
I love python  
python is great

Adjust 'file3.py' again:

```
```python
#!/usr/bin/python
#file3.py
blah = open("data.txt", "r")
blah.seek(5)
print blah.readline()
blah.close()
```
```

results:

learning python

# 4.1.3 Parsing a File

In the previous chapters you learned to parse strings on a very limited bases.  
This section will provide a more detailed example on how to parse  
information in a very simple way. **Pay ATTENTION to indentation!**

```
```python
#!/usr/bin/python
#parse.py
blah = open("data.txt", "r")
list=blah.readlines()
for i in list:
        if 'love' in i:
                new=i
print "print specific line 'love' in file"
print new
change=new.split()
print "print specific list in file as a list"
print change
print "print specific field in list 'love'"
print change[1]
for i in change:
    if 'python' in i:
            wow=i
```
```