```
int main()
{
    part part1;                    //define object
    //of class part
    part1.setpart(6244, 373, 217.55F); //call member function
    part1.showpart();              //call member function
    return 0;
}
```

This program features the class part. Instead of one data item, as SMALLOBJ had, this class has three:

+   • Modelnumber,
+   • Partnumber, and
+   • cost.

A single member function, setpart(), supplies values to all three data items at once. Another function, showpart(), displays the values stored in all three items.

In this example only one object of type part is created: part1. The member function setpart() sets the three data items in this part to the values 6244, 373, and 217.55. The member function showpart() then displays these values. Here is the output:

Model 6244, part 373, costs $217.55

This is a somewhat more realistic example than SMALLOBJ. If you were designing an inventory program you might actually want to create a class something like part. It is an example of a C++ object representing a physical object in the real world a widget part.

# Circles as Objects

In our next example we will examine an object used to represent a circle: the kind of circle displayed on your computer screen. An image is not quite as tangible an object as a widget part, which you can presumably hold in your hand, but you can certainly see such a circle when your program runs. The program creates three circles with various characteristics and displays them. Here is the listing for CIRCLES: