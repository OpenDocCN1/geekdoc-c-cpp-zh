![](bbox=[0.05, 0.02, 0.55, 0.23])

cout is classified as a stream object, which means it works with streams of data. To print a message on the screen, you send a string of characters to cout. Let's look at line 7 from Program 2-1:

```
cout << "Programming is great fun!";
```

![](bbox=[0.05, 0.42, 0.15, 0.5])

# Using cout to Display Output

The << operator is used to send the string "Programming is great fun!" to cout. When the symbol is used this way, it is called the stream-insertion operator. The item immediately to the right of the operator is sent to cout and then displayed on the screen.

> NOTE: The stream insertion operator is always written as two less-than signs with no space between them. Because you are using it to send a stream of data to the cout object, you can think of the stream insertion operator as an arrow that must point toward cout, as shown here.