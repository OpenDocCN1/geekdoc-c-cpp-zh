The keyword **new** is also known as the **new operator**; it is used to create objects. In this case, it creates 20 separate **sales**. You also can declare and create an array in one statement, such as the following:

```
double[] sales = new double[20];
```

> **NOTE** You will learn about creating other objects using the constructor in Chapter 6.

> **NOTE** You can change the size of an array associated with an identifier, if necessary. For example, if you declare `int[] array;`, you can assign five elements later with `array = new int[5];`; later in the program, you might alter the array size to 100 with `array = new int[100];`. Still later, you could alter it again to be either larger or smaller. Most other programming languages do not provide this capability. If you resize an array in this manner, the same identifier refers to a new array in memory and all the values are set to 0.

The statement `double[] sales = new double[20];` reserves 20 memory locations for 20 **sales** objects. Each object in an array is an **array element**. You can distinguish each element from the others in an array with a **subscript**. A **subscript** (also called an **index**) is an integer contained within square brackets that indicates the position of one of an array's elements. In C#, an array's elements are numbered beginning with 0, so you can legally use any subscript from 0 through 19 when working with an array that has 20 elements. In other words, the first **sales** array element is **sales[0]** and the last **sales** element is **sales[19]**. Figure 5-1 shows how the array of 20 sales figures appears in computer memory. The figure assumes that the array begins at memory address 20000. Because a **double** takes eight bytes of storage, each element of the array is stored in succession at an address that is eight bytes higher than the previous one.

![](bbox=[0.1, 0.53, 0.35, 0.9])

Figure 5-1 An array of 20 sales items in memory

> **NOTE** In C#, an array subscript must be an integer. For example, an array cannot contain an element with a subscript of 1.5.

> **NOTE** The first element in an array is sometimes called the “zeroth element.”