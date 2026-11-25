```
```python
def blah(self):
    print "My first name is ", self.first
    print "My last name is", self.last

a=hello('Doe', 'John')
a.blah()
```
```

Results:

My first name is John
My last name is Doe

Here is another example:

```
```python
#shop.py
class cart():
    def __init__(self):
        self.food = "beans"
        self.amt = 0
    def buyfood(self,amt):
        self.amt += amt
        print "You purchased",amt,"cans",self.food

checkout = cart()
checkout.buyfood(5)
```
```

Results:

You purchased 5 cans beans

# 6.1.5 Destructor

Here is a small example of a destructor. Though I hardly ever use destructors in my code, they do exist and can be useful.

```
```python
#des.py
class Des():
    def __init__(self, x):
        self.x = x
        print self.x, 'ready'
    def __del__(self):
        print self.x-1, 'destroyed'

x = Des(1)
```
```

Results:

1 ready