numeric operations on the values in a Table you can use toInt or toDouble on the String. So if you want to multiply two table values you could do this.

```
table(0,0).toString.toDouble*table(1,0).toString.toDouble
```

This is a bit verbose, but it is the price we pay for being able to put all types of different things in a Table.

If you play around with this enough you will probably stumble across the primary downfall of this approach, if the contents of the cell are not a number this will fail. To get around this, you would need to use the try/catch construct. We will discuss try-catch in detail in section 22.3. For now we will give a brief introduction. You might have seen that when something goes wrong with a statement the error message you get typically starts by giving you a type name that includes the word “Exception”. An exception is an object that indicates a problem and when something goes wrong the code will THROW an exception. If you know this might happen and you want to deal with it, you tell Scala you want to try some code and then CATCH the exception if one occurs. The exceptions you can catch are specified with cases, just like a match expression.

The try-catch in Scala can be used as an expression. If there is no exception you get the value of the code you tried to do. If there is an exception that has a matching case, the value will be what happens in that case. To help you understand this, consider the following function.

```
def asDouble(a:Any):Double = {
  try {
    if(a==null) 0.0 else a.toString.toDouble
  } catch {
    case e:NumberFormatException => 0.0
  }
}
```

This function takes an Any object and returns a number for it. If the value is null it returns zero. Otherwise, it uses the .toString.toDouble method calls shown above. In this function that code is put inside of a try that will catch a NumberFormatException. As the name implies, this is an exception that occurs when you try to make a number of something that does not have the right format. If that happens, the case gives back the value 0.0. The sum above could now be expressed in this way.

```
asDouble(table(0,0))*asDouble(table(1,0))
```

This code is more robust in that if a Table cell contains something that is not a number, instead of stopping with an exception, the code uses 0.0 for that cell.

# ## 11.5.1 Table Actions

You now know how to set up Tables as well as how to read and alter the values in them. For many applications this will be sufficient. The actions in a GUI can very often be initiated by having the user click a button or select a menu item and have the code initiated by that action utilize the values in the table. There are some applications, however, when you need to actually respond to events that occur with the Table itself. In this situation you need to listen to the Table or possibly the selection object in the Table.

There is a significant list of events that can happen with Tables. You can look in the API for complete information, but here is a list of the main ones.