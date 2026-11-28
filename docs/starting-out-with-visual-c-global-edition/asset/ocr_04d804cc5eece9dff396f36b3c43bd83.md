This is the recommended technique for creating structure instances because the new operator not only creates the instance in memory, but it also initializes the object’s fields with the default value of 0. (If the structure contains any fields that are reference variables, they are initialized with the special value null.) Here is an example of creating two instances of the Automobile structure using the new operator:

```
Automobile sportsCar = new Automobile();
Automobile pickupTruck = new Automobile();
```

# Accessing a Structure's Fields

Once you have created an instance of a structure, you can access its fields using the dot operator (a period). For example, suppose an application contains the Automobile structure declaration previously shown and the following code appears in a method:

```
1 Automobile sportsCar = new Automobile();
2 sportsCar.make = "Ford Mustang";
3 sportsCar.year = 1965;
4 sportsCar.mileage = 67500.0;
```

Line 1 creates an instance of the Automobile structure in memory. The object’s name is sportsCar. Line 2 assigns the string "Ford Mustang" to the sportsCar object’s make field. Line 3 assigns the value 1965 to the sportsCar object’s year field. Line 4 assigns the value 67,500.0 to the sportsCar object’s mileage field.

The following code shows another example using the same sportsCar object. These statements display the values of the object’s fields in message boxes.

```
1 MessageBox.Show(sportsCar.make);
2 MessageBox.Show(sportsCar.year.ToString());
3 MessageBox.Show(sportsCar.mileage.ToString());
```

The following is another example. This statement displays a message such as "1965 Ford Mustang with 67500 miles."

```
MessageBox.Show(sportsCar.year + " " + sportsCar.make +
 " with " + sportsCar.mileage + " miles.");
```

# Assigning One Structure Object to Another

You can use the assignment operator (=) to assign one structure object to another. For example, assume that car1 and car2 are both instances of the Automobile structure. The following statement assigns car1 to car2:

```
car2 = car1;
```

After this statement executes, the car2 object’s fields contain the same values as the car1 object’s fields.

# Passing Structure Objects to Methods

As with other types of objects, you can pass a structure object as an argument to a method. The following code shows a method named DisplayAuto that has been written to accept an instance of the Automobile structure as an argument:

```
1 private void DisplayAuto(Automobile auto)
2 {
3 MessageBox.Show(auto.year + " " + auto.make +
4 " with " + auto.mileage + " miles.");
5 }
```