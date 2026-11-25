# # 5 Exceptions

# ## 5.1 Exceptions

There is no doubt whatsoever that you have already watched your programs crash. Every time the crash occurs it prints out the all too familiar message "Traceback (most recent call last):" followed by your File 'name.py' a line number and some additional information telling you why the program crashed. The bottom line is that checking for errors is tedious and boring. However, you must master the basics of this section before moving forward in your software development career. Please note that exceptions are not the absolute answer to preventing your programs from crashing. Code can be very complex and some problems just can't be predicted. Lets see an example and crash a program:

```
```python
#!/usr/bin/python
#tro.py
x=int(raw_input("Enter a number: "))
print x
```
```

Run the program using any letter such as 'a' and you will get the following results:

**Pay ATTENTION to indentation!**

```
```text
Enter a number: a
Traceback (most recent call last):
    File "./tro.py", line 3, in <module>
        x=int(raw_input("Enter a number: "))
ValueError: invalid literal for int() with base 10: 'a'
```
```

The error is a ValueError. The 'raw_input' is wrapped with int(). This line expected an integer and you substituted an integer with a letter. To guide the user to enter the correct type of data, we rewrite 'tro.py' with the following information.

```
```python
#!/usr/bin/python
#tro1.py
try:
        x=int(raw_input("Enter a number: "))
        print x
except ValueError:
```
```