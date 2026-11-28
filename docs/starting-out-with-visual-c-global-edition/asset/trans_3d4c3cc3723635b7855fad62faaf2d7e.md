

```
11 // Declare a StreamReader variable.
12 StreamReader inputFile;
14 // Open the file and get a StreamReader object.
15 inputFile = File.OpenText("Values.txt");
18 // Read the file's contents into the array.
19 while (index < numbers.Length && !inputFile.EndOfStream)
20 {
21 numbers[index] = int.Parse(inputFile.ReadLine());
22 index++;
24 // Close the file.
25 inputFile.Close();
28 // Display the array elements in the list box.
29 foreach (int value in numbers)
30 {
31 outputListBox.Items.Add(value);
33 catch (Exception ex)
35 // Display an error message.
37 MessageBox.Show(ex.Message);
39 }
```

try-catch 语句处理任何与文件相关的错误。以下是 try 块中代码的摘要：

- 第 6 行和第 7 行创建一个包含五个元素的 `int` 数组。
- 第 10 行声明一个名为 `index` 的 `int` 变量，并将其初始化为 0。该变量将在循环中用于保存下标值。
- 第 13 行声明一个名为 `inputFile` 的 `StreamReader` 变量。（你在本代码示例中看不到它，但指令 using System.IO; 出现在文件顶部。这对于第 13 行中的 `StreamReader` 声明是必需的。）
- 第 16 行打开名为 Values.txt 的文件以进行读取。该语句执行后，`inputFile` 变量引用与该文件关联的 `StreamReader` 对象。
- 第 19 行是一个 `while` 循环的开始，该循环从文件中读取项并将其分配给 `numbers` 数组的元素。请注意，循环测试由 `&&` 运算符连接的两个布尔表达式。第一个表达式是 `index < numbers.Length`。此表达式的目的是防止循环写入数组末尾之外。当数组已满时，循环停止。第二个表达式是 `!inputFile.EndOfStream`。此表达式的目的是防止循环读取文件末尾之外的内容。当文件中没有更多值可读时，循环停止。
- 在循环内部，第 21 行从文件中读取一行文本，将其转换为 `int`，并将 `int` 赋值给 `numbers[index]`。然后，第 22 行递增 `index`。
- 第 26 行关闭文件。
- 第 29–32 行中的 `foreach` 循环在 `outputListBox` 控件中显示数组元素。

图 7-14 显示了单击 `Get Values` 按钮后的应用程序窗体。

### 图 7-14 文件转数组窗体

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_433_0.png)

## 7.4 将数组作为参数传递给方法

**概念：** 数组可以作为参数传递给方法。要传递数组，你需要传递引用该数组的变量。

有时你会想要编写一个接受整个数组作为参数并对数组执行操作的方法。例如，以下代码显示一个名为 ShowArray 的方法。该方法接受一个字符串数组作为参数并在消息框中显示每个元素。

```
1 private void ShowArray(string[] strArray)
2 {
3    foreach (string str in strArray)
4    {
5       MessageBox.Show(str);
6    }
7 }
```

请注意在第 1 行中，该方法有一个名为 strArray 的参数变量，且该参数的数据类型为 string[]。表达式 string[] 表示此参数变量是对字符串数组的引用。当你调用此方法时，必须将一个字符串数组作为参数传递。

当你调用方法并传递数组作为参数时，你只需传递引用该数组的变量。以下代码显示了如何调用 ShowArray 方法（之前所示）的示例：

```
1 // Create an array of strings.
2 string[] people = { "Bill", "Jill", "Phil", "Will" };
3
4 // Pass the array to the ShowArray method.
5 ShowArray(people);
```

第 2 行创建一个名为 people 的字符串数组，并用四个字符串对其进行初始化。第 5 行调用 ShowArray 方法并将 people 数组作为参数传递。

请记住，数组始终是按引用传递的。当你将数组作为参数传递时，传递到参数变量中的是对数组的引用。图 7-15 对此进行了说明。如图所示，people 变量包含对数组的引用。当 people 变量传递给 ShowArray 方法时，对数组的引用被传递到 strArray 参数变量中。图 7-16 显示，在 ShowArray 方法执行期间，people 变量和 strArray 参数变量引用内存中的同一数组。

### 图 7-15 作为参数传递的数组

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_434_0.png)

### 图 7-16 people 和 strArray 变量引用同一数组

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_434_1.png)

由于数组始终是按引用传递的，接收数组作为参数的方法可以访问实际数组（而不是数组的副本）。例如，在 Student Sample Programs 的 Chap07 文件夹中，你会找到一个名为 Array Argument 的项目。图 7-17 显示了用户单击 Go 按钮后的应用程序窗体。

### 图 7-17 数组参数应用程序

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_434_2.png)

以下代码显示了 goButton 控件的 Click 事件处理程序，以及一个名为 SetToZero 的方法：

```
1 // Click event handler for the goButton control.
2 private void goButton_Click(object sender, EventArgs e)
3 {
4     // Create an int array.
5     int[] numbers = { 1, 2, 3 };
6
7     // Display the array in the list box.
8     outputListBox.Items.Add("The array's original contents:");
9     foreach (int number in numbers)
10    {
11        outputListBox.Items.Add(number);
12    }
13
14    // Pass the array to the SetToZero method.
15    SetToZero(numbers);
16
17    // Display the array in the list box again.
18    outputListBox.Items.Add("");
19    outputListBox.Items.Add("After calling SetToZero:");
20    foreach (int number in numbers)
21    {
22        outputListBox.Items.Add(number);
23    }
24 }
25
26 // The SetToZero method accepts an int array as an
27 // argument and sets its elements to 0.
28 private void SetToZero(int[] iArray)
29 {
30    for (int index = 0; index < iArray.Length; index++)
31    {
32        iArray[index] = 0;
33    }
34 }
```

让我们更仔细地查看 goButton_Click 事件处理程序：

- 第 5 行创建一个名为 numbers 的 int 数组，并用值 1、2 和 3 对其进行初始化。第 8 行在 outputListBox 控件中显示字符串 "The array's original contents:"。
- 第 9–12 行中的 foreach 循环在 outputListBox 控件中显示 numbers 数组的内容。请查看图 7-17 并注意，数组的值为 1、2 和 3。
- 第 15 行调用 SetToZero 方法，并将 numbers 数组作为参数传递。
- 第 18 行在 outputListBox 控件中显示一个空行，第 19 行显示字符串 "After calling SetToZero:"。
- 第 9–12 行中的 foreach 循环在 outputListBox 控件中显示 numbers 数组的内容。请查看图 7-17 并注意，数组的值现在为 0、0 和 0。

如图 7-17 所示，SetToZero 方法更改了 numbers 数组中存储的值。让我们查看 SetToZero 方法：

- 请注意在第 28 行中，该方法接受一个 int 数组作为参数。参数变量的名称为 iArray。
- 第 30 行是一个 `for` 循环的开始，该循环遍历数组。随着循环迭代，`index` 变量被赋值为 0、1、2 等等。只要 `index` 小于 `iArray.Length`，循环就会继续迭代。
- 第 32 行的语句将 0 赋值给数组元素 `iArray[index]`。

由于 `iArray` 参数是作为参数传递的数组的引用，第 32 行的语句将 0 赋值给 `numbers` 数组的一个元素。

## 将 `ref` 和 `out` 与数组参数一起使用

你在前面的示例中看到了，数组始终是按引用传递的。当你将数组作为参数传递给方法时，该方法可以通过其参数变量直接访问数组。但是，该方法无法访问用于传递数组的原始引用变量。例如，在 Student Sample Programs 的 `Chap07` 文件夹中，你会找到一个名为 `Change Array 1` 的项目。图 7-18 显示了用户单击 `Go` 按钮后的应用程序窗体。以下代码显示了 `Go` 按钮的 Click 事件处理程序以及一个名为 `ChangeArray` 的方法：

### 图 7-18 更改数组演示 1 应用程序

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_436_0.png)

```
1 private void goButton_Click(object sender, EventArgs e)
2 {
3     // Create an int array.
4
5     int[] numbers = { 1, 2, 3 };
6
7     // Display the numbers array's contents.
8     outputListBox.Items.Add("The array's original contents:");
9     foreach (int value in numbers)
10         outputListBox.Items.Add(value);
11     }
12
13     // Pass the numbers array to the ChangeArray method.
14     ChangeArray(numbers);
15
16     // Display the numbers array's contents.
17     outputListBox.Items.Add("After calling ChangeArray:");
18     foreach (int value in numbers)
19         outputListBox.Items.Add(value);
20     }
21
22 }
23
24 private void ChangeArray(int[] iArray)
```

