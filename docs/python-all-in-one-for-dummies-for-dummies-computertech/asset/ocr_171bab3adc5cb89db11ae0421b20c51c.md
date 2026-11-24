You can certainly play around with these methods in a Jupyter Notebook, the Python prompt, or a .py file. Figure 1-16 shows some examples in a Jupyter Notebook using three variables named s1, s2, and s3 as strings to experiment with. The result of running the code appears below the code.

> Don't bother trying to memorize or even make sense of every string method. Remember instead that if you need to operate on a string in Python, you can google python 3 string methods to find out what's available.

```
s1 = "There is no such word as scheissenlodrop"
s2 = "A b c"
s3 = "ABC"
# Print first letter, the rest lowercase
print(s1.capitalize())
print(s1.lower())
# Count the number of spaces in s1
print(s1.count(' '))
# Find the dot in s1
print(s1.find('.'))
print(s1.index('.'))
# Is s1 all lowercase letters?
print(s1.islower())
print(s2.islower())
print(s3.islower())
# Strip leading and trailing whitespace from s2
print(s2.lstrip())
print(s2.rstrip())
# String splitting and trailing characters from s2
print(s2.split())
# Swap the case of letters in s3
print(s3.swapcase())
# Show s1 in title case (initial caps)
print(s1.title())
# Show s1 in uppercase
print(s1.upper())
print(s3.upper())

Abc
ABC
ABC
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ValueError: substring not found
0
False
True
False
['A', 'b', 'c']
aBc
There Is No Such Word As Scheissenlodrop
THERE IS NO SUCH WORD AS SCHEISSENLODROP
THERE IS NO SUCH WORD AS SCHEISSENLODROP
```

FIGURE 1-16: Playing around with Python 3 string functions.

# # Uncovering Dates and Times

In the world of computers, we often use dates and times for scheduling, or for calculating when something is due or how many days it's past due. We sometimes use timestamps to record exactly when some user did something or when some event occurred. There are lots of reasons for using dates and times in Python, but perhaps surprisingly, no built-in data type for them exists like the ones for strings and numbers.