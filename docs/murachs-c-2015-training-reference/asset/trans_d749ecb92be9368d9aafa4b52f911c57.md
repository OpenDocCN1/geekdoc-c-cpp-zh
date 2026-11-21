

### Code that creates a reference to another array

```
double[] inches1 = new double[3] {1,2,3};
double[] inches2 = inches1;
inches2[2] = 4; // changes the third element
```

### Code that reuses an array variable

```
inches1 = new double[20]; // make a new array with 20 elements
```

### How to copy elements of one array to another array

### The syntax for copying elements of an array

```
Array.Copy(fromArray, toArray, length);
```

### Another way to copy elements from one array to another

```
Array.Copy(fromArray, fromIndex, toArray, toIndex, length);
```

### Code that copies all the elements of an array

```
double[] inches = new double[3] {1,2,3};
double[] centimeters = new double[3];
Array.Copy(inches, centimeters, inches.Length);
for (int i = 0; i < centimeters.Length; i++)
centimeters[i] *= 2.54; // set the new values for this array
```

### Code that copies some of the elements of an array

```
string[] names = {"Martinez", "Murach", "Boehm"};
string[] lastTwoNames = new string[2];
Array.Copy(names, 1, lastTwoNames, 0, 2);
```

### Description

- 数组是引用类型，这意味着数组变量包含对数组对象的引用。要创建对现有数组的另一个引用，请将数组赋值给另一个数组变量。然后，两个数组变量都指向内存中的同一数组。
- 要重用数组变量，使其引用包含更多或更少元素的数组，请创建一个新数组并将其赋值给该变量。这样做时，原始数组将被丢弃，除非另一个数组变量引用它。
- 要将一个数组的元素复制到另一个数组，请使用 Array 类的 Copy 方法。
- 要从数组的第一个元素开始复制指定数量的元素，可以使用上面显示的第一种语法。然后，使用 length 参数指定要复制的元素数量。
- 要指定要复制的数组中的第一个元素，请使用上面显示的第二种语法。然后，fromIndex 参数指定要复制的第一个元素的索引，toIndex 参数指定第一个元素被复制到的索引，length 参数指定要复制的元素数量。
- 复制数组时，目标数组必须与源数组类型相同，并且必须足够大以接收复制到其中的所有元素。

## How to code methods that work with arrays

图 8-11 介绍了可用于编写返回和接受数组的方法的技术。要从方法返回数组，请在方法的返回类型后加上方括号，如第一个示例所示。然后，在方法代码中定义一个数组，并使用 return 语句返回该数组。

要调用返回数组的方法，请使用调用任何其他方法时所用的相同技术。在此图中，调用 GetRateArray 方法的语句声明一个数组变量，并将方法的返回值赋给该变量。在此情况下，该方法需要一个参数来提供数组应包含的元素数量。

第二个示例展示了如何编写接受数组作为参数的方法。为此，请在接受参数的参数数据类型后加上方括号，以指示它是一个数组。然后，在方法内，可以使用所有学习过的处理数组的技术来处理此参数。在此情况下，一个名为 ToCentimeters 的方法用于将数组中的英寸测量值转换为厘米。

要调用定义了数组参数的方法，只需像这里所示传递一个数组参数。但是请注意，与其他参数不同，数组会自动按引用传递。因此，对数组参数中存储的值所做的任何更改都会反映在调用方法中引用该数组的任何数组变量中。例如，在此图中，调用 ToCentimeters 方法后，measurements 数组中的值会被更新。

第三个示例展示了如何将 params 关键字与数组参数一起使用。使用此关键字时，调用方法的语句可以将数组传递给方法，也可以传递一组值。此图中的第三个示例对此进行了说明。在此处，调用方法的语句传递三个值，这些值随后存储在数组参数中。然后，在将这些值转换为厘米后，数组会被传回给调用方法。

因为使用 params 关键字的 ToCentimeters 方法可以接受数组或一组值，所以它比第一个 ToCentimeters 方法更灵活。但是，使用 params 关键字时应注意一些限制。首先，只能在方法中的一个参数上使用此关键字。其次，如果方法定义了两个或更多参数，则必须在最后一个参数上编写此关键字。

### How to return an array from a method

### The code for a method that returns an array

```
private decimal[] GetRateArray(int elementCount)
{
    decimal[] rates = new decimal[elementCount];
    for (int i = 0; i < rates.Length; i++)
        rates[i] = (decimal) (i + 1) / 100;
    return rates;
}
```

### A statement that calls the method

```
decimal[] rates = this.GetRateArray(4);
```

### How to code a method that accepts an array argument

### A method that converts inches to centimeters

```
private void ToCentimeters(double[] measurements)
{
    for (int i = 0; i < measurements.Length; i++)
        measurements[i] *= 2.54;
}
```

### Statements that declare the array and call the method

```
double[] measurements = {1,2,3};
this.ToCentimeters(measurements);
```

### How to code a method that uses the params keyword

### A method that converts inches to centimeters

```
private double[] ToCentimeters(params double[] measurements)
{
    for (int i = 0; i < measurements.Length; i++)
        measurements[i] *= 2.54;
    return measurements;
}
```

### A statement that calls the method

```
double[] measurements = this.ToCentimeters(1,2,3);
```

### Description

- 要从方法返回数组，请在返回类型声明后编写一组方括号，以指示返回类型是数组。
- 要将数组作为方法的参数接受，请在参数类型后编写一组方括号，以指示该参数是数组。默认情况下，数组按引用传递。
- 如果要将未分组在数组中的两个或多个参数传递给方法，并让方法将值存储在数组中，可以在参数声明中包含 params 关键字。在数组类型和名称之前编写此关键字，可以将其编写在单个参数上，并且必须将其编写在最后一个参数上。

## How to use the null-conditional operator

C# 2015 提供了一种名为 null-conditional 运算符的新运算符，使测试对象（如本章中看到的数组以及数组元素）中的 null 值变得更加容易。图 8-12 说明了此运算符的工作原理。

在此处，第一个示例中的语句创建一个名为 initials 的数组并将其赋值为 null。然后，第二个示例中的语句尝试访问数组中的第一个元素并将其转换为大写。但是，由于数组的值为 null，此语句将引发 NullReferenceException。

如果数组不包含 null 值，但元素包含，情况也是如此。例如，假设数组是这样创建的，包含三个元素：`string[] initials = new string[3];`

然后，由于元素是引用类型，它们默认被赋值为 null。因此，如果语句尝试访问数组中的任何元素，它将引发 NullReferenceException。

防止 NullReferenceException 的一种方法是使用嵌套 if 语句，如本图中第三个示例所示。在此处，外部 if 语句检查数组本身不包含 null 值。然后，内部 if 语句检查数组的第一个元素不包含 null 值。如果这两个条件都为真，则可以访问数组的第一个元素而不会引发 NullReferenceException。

使用 C# 2015，还可以使用 null-conditional 运算符来检查数组和数组元素中的 null 值。此运算符由单个问号 (?) 组成，如本图中第四个示例所示。在此处，第一个 null-conditional 运算符检查 initials 数组是否包含 null 值。如果是，则将 null 值赋给 firstInitial 变量且不再进行进一步处理。

如果数组不包含 null 值，处理将继续。然后，第二个 null-conditional 运算符检查数组的第一个元素是否包含 null 值。如果是，则将 null 值赋给 firstInitial 变量且不再进行进一步处理。但是，如果元素不包含 null 值，则将其转换为大写并赋给 firstInitial 变量。如您所见，这比使用嵌套 if 语句要简洁得多。

本图中最后一个示例表明，使用 null-conditional 运算符时，接收返回值的任何变量都必须能够存储 null 值。例如，在此语句中，Length 属性用于返回 initials 数组的长度。但是，如果未为数组分配长度，则此语句将返回 null 值，因为它包含 null-conditional 运算符。因此，接收返回值的 int 变量必须定义为可空类型。

虽然本图仅展示了如何将 null-conditional 运算符与数组一起使用，但您应知道可以将它们与任何对象一起使用。例如，可以将它们与即将学习的集合一起使用。还可以将它们与将在第 3 节中学习创建的自定义对象一起使用。

