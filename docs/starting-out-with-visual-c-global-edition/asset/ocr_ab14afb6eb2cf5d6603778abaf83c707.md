# # Passing an Object to a Method

When you are developing applications that work with objects, you often need to write methods that accept objects as arguments. For example, the following code shows a method named ShowCoinStatus that accepts a Coin object as an argument:

```
```
1 private void ShowCoinStatus(Coin coin)
2 {
3    MessageBox.Show("This side of the coin is up: " +
4                   coin.GetSideUp());
5 }
```
```

The following code sample shows how we might create a Coin object and then pass it as an argument to the ShowCoinStatus method:

```
```
Coin myCoin = new Coin();
ShowCoinStatus(myCoin);
```
```

Because classes are reference types, objects that are instances of a class are *always* passed by reference. When you pass an object that is an instance of a class as an argument, the thing that is passed into the parameter variable is a reference to the object. As a result, the method that receives the object as an argument has access to the actual object (not a copy of the object). For example, look at the following Flip method:

```
```
1 private void Flip(Coin coin)
2 {
3    coin.Toss();
4 }
```
```

This method accepts a Coin object as an argument, and it calls the object's Toss method. The following code demonstrates the method being called:

```
```
1 // Create a Coin object.
2 Coin myCoin = new Coin();
3
4 // This will display "Heads".
5 MessageBox.Show(myCoin.GetSideUp());
6
7 // Pass the object to the Flip method.
8 Flip(myCoin);
9
10 // This might display "Heads", or it might
11 // display "Tails".
12 MessageBox.Show(myCoin.GetSideUp());
```
```

The statement in line 2 creates a Coin object, referenced by the variable myCoin. Line 5 displays the value of the myCoin object's sideUp field. Because the object's constructor set the sideUp field to "Heads", we know that line 5 will display the string "Heads". Line 8 calls the Flip method, passing the myCoin object as an argument, by reference. Inside the Flip method, the myCoin object's Toss method is called. Line 12 displays the value of the myCoin object's sideUp field again. This time, we cannot predict whether "Heads" or "Tails" will be displayed because the myCoin object's Toss method has been called.

# ## Checkpoint

+   9.1 How is a class like a blueprint?

+   9.2 Briefly describe the process of writing a class declaration.

+   9.3 What is a constructor?