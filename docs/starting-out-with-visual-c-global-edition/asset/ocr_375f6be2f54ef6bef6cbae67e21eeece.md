```
35     return sideUp;
36     }
37 }
```

The first line is the class header. It specifies that the name of the class is Coin. The curly braces that appear in lines 2 and 37 enclose the contents of the class. Let's take a closer look at the code inside the class:

Line 4: This statement declares a field named sideUp. The sideUp field is a string variable that indicates which side of the coin is facing up. If the heads side is facing up, the string "Heads" is assigned to this field. If the tails side is facing up, the string "Tails" is assigned to this field.

Notice that the field declaration begins with the keyword private. The keyword private is an access modifier that specifies the field cannot be directly accessed by statements outside the class.

By using the private access modifier, a class can hide its data from code outside the class. When a class's fields are hidden from outside code, the data is protected from accidental corruption. It is common practice to make all a class's fields private and to provide access to those fields through methods only.

Lines 7–10: This code defines a special method known as a constructor. A constructor is a method that is automatically executed when an object is created. In most cases, a constructor is used to initialize an object's fields with starting values. It is called a constructor because it helps construct an object.

This constructor performs a simple task: In line 9, it assigns the string "Heads" to the sideUp field. As a result, any time we create an object of the Coin class, that object's sideUp field will initially be assigned the string "Heads".

Notice the following about the constructor header in line 7:

+   - The name of the constructor is the same as the name of the class. In this case, the name of the constructor is Coin.
+   - The header does not specify a return type—not even void.
+   - The constructor header begins with the public access modifier. In most cases, a class's constructor is public. In this book we always use the public access modifier with constructors.

Lines 13–29: This code defines a void method named Toss. Notice that the public access modifier is used in the method header in line 13. Because the method is public, it can be called from code outside the Coin class.

The purpose of the Toss method is to simulate the tossing of the coin. When the method is called, line 16 creates a Random object, referenced by the rand variable. The if statement in line 21 gets a random number in the range of 0 through 1. If the number is 0, then line 23 assigns the string "Heads" to the sideUp field. Otherwise, line 27 assigns the string "Tails" to the sideUp field.

Lines 33–36: This code defines a method named GetSideUp. Notice that the public access modifier is used in line 33, which means that the method can be called from code outside the Coin class. Also notice that the method returns a string.

The purpose of the GetSideUp method is to return a string indicating which side of the coin is facing up. Notice that in line 35 the value of the sideUp field is returned.

# Creating an Object

Remember, a class is not an object but a description of an object. The Coin class specifies what a Coin object is made of, but it does not create a Coin object in memory. To create a Coin object, we must write a statement such as this:

```
Coin myCoin = new Coin();
```