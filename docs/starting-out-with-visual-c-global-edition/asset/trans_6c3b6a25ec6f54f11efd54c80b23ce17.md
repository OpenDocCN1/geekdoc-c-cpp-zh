

请注意在第 1 行中，该方法有一个名为 auto 的参数变量，其数据类型为 Automobile。当我们调用此方法时，会将一个 Automobile 对象作为参数传递，如下面的代码所示：

```
1 // Create an instance of the Automobile structure.
2 Automobile sportsCar = new Automobile();
3
4 // Assign values to the object's fields.
5 sportsCar.make = "Chevy Corvette";
6 sportsCar.year = 1970;
7 sportsCar.mileage = 50000.0;
8
9 // Display the object's fields.
10 DisplayAuto(sportsCar);
```

在第 10 行，sportsCar 对象作为参数传递给 DisplayAuto 方法。在 DisplayAuto 方法内部，auto 参数包含 sportsCar 对象的副本。

结构对象可以按值传递或按引用传递。通常，结构对象是按值传递的。参数变量包含参数的副本，对参数所做的任何更改都不会影响原始参数。但是，如果接收方法需要更改原始参数的内容，则可以在参数声明中使用 ref 或 out 关键字。下面的代码显示了使用 Automobile 类型引用参数的方法。假设应用程序的窗体中有名为 makeTextBox、yearTextBox 和 mileageTextBox 的 TextBox 控件。

```
1 private void GetData(ref Automobile auto)
2 {
3     try
4     {
5         // Get the data from the TextBoxes.
6         auto.make = makeTextBox.Text;
7         auto.year = int.Parse(yearTextBox.Text);
8         auto.mileage = double.Parse(mileageTextBox.Text);
9     }
10    catch (Exception ex)
11    {
12        // Display the exception message.
13        MessageBox.Show(ex.Message);
14    }
15 }
```

请注意，auto 参数使用 ref 关键字声明。第 6–8 行的语句从 TextBox 控件获取数据，并将该数据分配给 auto 参数的字段。由于 auto 是 ref 参数，这些值实际上被分配给作为参数传递给方法的对象。

当我们调用此方法时，会按引用传递一个 Automobile 对象，如下所示：

```
1 // Create an instance of the Automobile structure.
2 Automobile car = new Automobile();
3
4 // Get data for the object.
5 GetData(ref car);
```

方法执行后，car 对象包含输入到 TextBox 控件中的数据。

## 比较结构对象

您不能直接对结构对象执行比较操作。例如，假设 sportsCar 和 raceCar 是 Automobile 结构的实例。以下语句会导致错误：

```
if (sportsCar == raceCar) // Error!
```

要比较两个结构对象，必须比较各个字段，如下面的代码所示：

```
if (sportsCar.make == raceCar.make &&
    sportsCar.year == raceCar.year &&
    sportsCar.mileage == raceCar.mileage)
{
    MessageBox.Show("The two are equal.");
}
```

## 结构对象数组

结构对象可以存储在数组中。例如，假设前面显示的 Automobile 结构存在于应用程序中。以下代码创建一个包含五个 Automobile 对象的数组：

```
const int SIZE = 5;
Automobile[] cars = new Automobile[SIZE];
```

创建结构数组时，数组的每个元素都是一个结构实例，每个实例的字段都初始化为 0。（如果任何字段是引用变量，则将其初始化为 null 值。）

可以通过下标访问结构数组的每个元素。例如，cars[0] 是数组中的第一个对象，cars[1] 是第二个对象，依此类推。要访问任何元素的字段，只需在下标后放置点运算符和字段名。例如，以下表达式引用 cars[2] 的 mileage 成员：

```
cars[2].mileage
```

以下 for 循环遍历 cars 数组，显示每个元素中存储的数据：

```
for (int index = 0; index < cars.Length; index++)
{
    MessageBox.Show(cars[index].year + " " +
        cars[index].make + " with " +
        cars[index].mileage + " miles.");
}
```

您也可以使用 foreach 循环遍历结构数组中的所有元素，如下面的代码所示：

```
foreach (Automobile aCar in cars)
{
    MessageBox.Show(aCar.year + " " +
        aCar.make + " with " +
        aCar.mileage + " miles.");
}
```

## 在 List 中存储结构对象

在第 7 章中，我们讨论了 List 类，它是存储对象集合的容器。以下是创建可容纳 Automobile 对象的 List 的示例：

```
List<Automobile> carList = new List<Automobile>();
```

此语句创建一个由 carList 变量引用的 List 对象。请注意，单词 Automobile 写在单词 List 后面紧跟的尖括号 <> 内。这指定 List 只能容纳 Automobile 数据类型的对象。

要将结构对象添加到 List 中，请使用 Add 方法。以下代码显示一个示例：

```
1 // Create a List to hold Automobile objects.
2 List<Automobile> carList = new List<Automobile>();
3
4 // Create an instance of the Automobile structure.
5 Automobile sportsCar = new Automobile();
6
7 // Assign values to the object's fields.
8 sportsCar.make = "Chevy Corvette";
9 sportsCar.year = 1970;
10 sportsCar.mileage = 50000.0;
11
12 // Add the object to the List.
13 carList.Add(sportsCar);
```

第 2 行的语句创建一个名为 carList、可容纳 Automobile 对象的 List。第 5 行创建一个名为 sportsCar 的 Automobile 结构实例，第 8–10 行为对象的字段赋值。第 13 行将对象添加到 List 中。

请记住，结构对象是值类型对象，当您将值类型对象添加到 List 中时，List 将包含该对象的副本。例如，请看以下代码：

```
1 // Create a List to hold Automobile objects.
2 List<Automobile> carList = new List<Automobile>();
3
4 // Create an instance of the Automobile structure.
5 Automobile sportsCar = new Automobile();
6
7 // Assign values to the object's fields.
8 sportsCar.make = "Chevy Corvette";
9 sportsCar.year = 1970;
10 sportsCar.mileage = 50000.0;
11
12 // Add the object to the List.
13 carList.Add(sportsCar);
14
15 // Assign new values to the object's fields.
16 sportsCar.make = "Ford Mustang";
17 sportsCar.year = 1965;
18 sportsCar.mileage = 67500.0;
19
20 // Add the object to the List.
21 carList.Add(sportsCar);
```

第 2 行的语句创建一个名为 carList、可容纳 Automobile 对象的 List。第 5–10 行创建一个名为 sportsCar 的 Automobile 对象并为其字段赋值。第 13 行将 sportsCar 对象添加到 List 中。当第 13 行执行时，会创建 sportsCar 对象的副本并将其存储在 List 中。（之所以会发生这种情况，是因为 sportsCar 对象是值类型对象。）此时，存在两个 Automobile 结构实例：sportsCar 对象和 List 中的 sportsCar 对象的副本。

第 16–18 行为 sportsCar 对象的字段赋予新值，然后第 21 行再次将 sportsCar 对象添加到 List 中。同样，会创建 sportsCar 对象的副本并将其添加到 List 中。此时，存在三个 Automobile 结构实例：sportsCar 对象和 List 中的两个对象。

让我们看一个完整的程序，演示结构对象可以添加到 List 中。在本书学生示例程序的 Chap08 文件夹中，您会找到一个名为 Car List 的项目。图 8-10 显示了设计器中的应用程序窗体。

### 图 8-10 Car List 应用程序的窗体

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_532_0.png)

运行应用程序时，您可以将汽车数据输入到 TextBox 控件中。单击 addButton 控件时，该数据会被分配给一个 Automobile 对象，然后添加到 List 中。您可以随意重复此操作多次。单击 displayButton 控件时，List 中每个对象的数据会显示在 carListBox 控件中。图 8-11 显示了在向 List 中添加四个对象并单击 displayButton 控件后的应用程序窗体示例。

### 图 8-11 显示数据的 Car List 应用程序窗体

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_532_1.png)

程序 8-5 显示了应用程序的 Form1 代码。让我们仔细看一下：

第 13–18 行：在这些行中声明了 Automobile 结构。

第 23 行：此语句创建一个可容纳 Automobile 对象的 List。请注意，List 在 Form1 类中声明为字段。类中的所有方法都可以访问它。

