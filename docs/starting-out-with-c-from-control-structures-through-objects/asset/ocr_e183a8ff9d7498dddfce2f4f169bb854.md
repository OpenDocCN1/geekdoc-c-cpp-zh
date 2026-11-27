# Figure 9-2

![](bbox=[0.176, 0.137, 0.796, 0.403])

Inside the showValues function, anything that is done to the values parameter is actually done to the numbers array. We can say that the values parameter references the numbers array.

Also recall from Chapter 6 that we discussed reference variables. A reference variable acts as an alias for another variable. It is called a reference variable because it references another variable in the program. Anything that you do to the reference variable is actually done to the variable it references. For example, suppose we have the variable jellyDonuts and we pass the variable to the getOrder function, as shown here:

```
int jellyDonuts;
getOrder(jellyDonuts);
```

Here is the definition for the getOrder function:

```
void getOrder(int &donuts)
{
    cout << "How many doughnuts do you want? ";
    cin >> donuts;
}
```

In the function, the donuts parameter is a reference variable, and it receives the address of the jellyDonuts variable. It works like a pointer because it “points” to the jellyDonuts variable as shown in Figure 9-3.

Inside the getOrder function, the donuts parameter references the jellyDonuts variable. Anything that is done to the donuts parameter is actually done to the jellyDonuts variable. When the user enters a value, the cin statement uses the donuts reference variable to indirectly store the value in the jellyDonuts variable.

Notice that the connection between the donuts reference variable and the jellyDonuts argument is automatically established by C++ when the function is called. When you are writing this code, you don’t have to go to the trouble of finding the memory address of the