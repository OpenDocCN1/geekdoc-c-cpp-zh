called upcasting, and Java does it automatically, so you don't have to code a casting operator. Thus the following code is legal:

```
Ball b = new BaseBall();
```

Here an object of type BaseBall is created. Then a reference to this object is assigned to the variable b, whose type is Ball, not BaseBall.

Now suppose that you have a method in a ball-game application named hit that's declared like this:

```
public void hit(Ball b)
```

In other words, this method accepts a Ball type as a parameter. When you call this method, you can pass it either a Ball object or a BaseBall object, because BaseBall is a subclass of Ball. So the following code works:

```
BaseBall b1 = new BaseBall();
hit(b1);
Ball b2 = b1;
hit(b2);
```

![](bbox=[0.14, 0.48, 0.22, 0.55])

Automatic casting doesn't work the other way, however. Thus you can't use a Ball object where a BaseBall object is called for. Suppose your program has a method declared like this:

```
public void toss(BaseBall b)
```

Then the following code does not compile:

```
Ball b = new BaseBall();
toss(b); // error: won't compile
```

You can explicitly cast the b variable to a BaseBall object, however, like this:

```
Ball b = new BaseBall();
toss((BaseBall) b);
```

Note that the second statement throws an exception of type ClassCastException if the object referenced by the b variable isn't a BaseBall object. So the following code won't work:

```
Ball b = new SoftBall();
toss((BaseBall) b); // error: b isn't a Softball
```