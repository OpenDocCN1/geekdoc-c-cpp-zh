```
void setup()
{
    size(200, 200);

Circle littleCircle;
littleCircle = new Circle();

}
```

The new operator in our added statement causes Processing to set aside the necessary space in memory to hold the contents of a Circle object and store the address of this memory location in the littleCircle variable. Also, as in the case of an array, each of the object's attribute variables of primitive type is initialized to the default value for that type. Thus, in this particular case, the three int attribute variables of the littleCircle object are all initialized to 0. We can visualize this behind-the-scenes result as

![](bbox=[0.25, 0.38, 0.75, 0.5])

Inserting the following statement into our setup() function, will enable us to verify that our littleCircle variable now contains a memory address:

```
print(littleCircle);
```

Thus, our program is now

```
void setup()
{
    size(200, 200);

Circle littleCircle;
littleCircle = new Circle();

print(littleCircle);

}

class Circle
{
int column;
int row;
int diameter;
```