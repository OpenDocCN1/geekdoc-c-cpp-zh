Now, suppose that we want to refer to a particular element in our array. In Processing, the way to do this is simply by giving the name of the array, followed by the desired row number, enclosed in square brackets. The row number that refers to a particular element in an array is called an **index** or **subscript**. For example, we can refer to the element in row 3 of the temperatures array as

```
`temperatures [3]`
```

| temperatures |
|---|
| 0 | 57 |
| 1 | 10 |
| 2 | 32 |
| 3 | 78 |
| 4 | 212 |
| 5 | 101 |

Using our array terminology, we can say that this element in the `temperatures` array has an index (or subscript) of 3. Likewise, we can say that the element currently stored in `temperatures[3]` is 78. Notice that this element has an index of 3, but it is the **fourth** element in the array because the first index of any array is zero.

# # Declaring an Array

Let's actually create the above `temperatures` array as a variable in Processing. Select **File > New** to start a new program. Save this program as **TempsArray**.

![](bbox=[0.43, 0.59, 0.56, 0.65])

The first step in creating an array variable is **declaring** it. As usual when declaring a variable, we begin the declaration for an array variable by specifying a **type**:

```
`int`
```

However, when we declare an **array** variable, we are specifying the type of **all** the elements that will be stored in the array. For this reason, when specifying the type of an array variable, we add left and right **square brackets** after the type specifier:

```
`int []`
```