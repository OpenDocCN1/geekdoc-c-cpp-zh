

假设你有以下语句：

```
int[] intList = new int[10];
double[] doubleNumList = new double[15];
int number;
```

以下语句使用实际参数 intList、doubleNumList 和 number 调用该方法：

```
arraysAsFormalParameter(intList, doubleNumList, number);
```

## 赋值运算符、关系运算符和数组：一项注意事项

考虑以下语句：

```
int[] listA = {5, 10, 15, 20, 25, 30, 35}; //Line 1
int[] listB = new int[listA.length]; //Line 2
```

第 1 行语句创建大小为 7 的数组 listA 并初始化该数组。请注意，listA.length 的值为 7。第 2 行语句使用 listA.length 的值创建大小为 7 的数组 listB（参见图 9-7）。

![](img/385f0ac1812333f7bf8ea10e955cbe13_602_0.png)

图 9-7 数组 listA 和 listB

你可以使用赋值运算符将 listA 赋值给 listB，并使用关系运算符比较 listA 与 listB。但是，获得的结果可能不是你所期望的。

例如，考虑以下语句：

```
listB = listA;
```

在这里，你可能期望 listA 的元素被复制到 listB 的对应元素中。然而，情况并非如此。因为 listA 是引用变量，其值是一个引用，即内存地址。因此，上述语句将 listA 的值复制到 listB，执行该语句后，listA 和 listB 都引用同一个数组（参见图 9-8）。

![](img/385f0ac1812333f7bf8ea10e955cbe13_603_0.png)

图 9-8 执行语句 listB = listA; 后的数组

请回顾，这称为数据的浅拷贝。

要将 listA 的元素复制到 listB 的对应元素中，你需要提供逐元素复制，如下面的循环所示：

```
for (int index = 0; index < listA.length; index++)
    listB[index] = listA[index];
```

执行该语句后，listA 和 listB 各自引用自己的数组，并且 listA 的元素被复制到 listB 的对应元素中（参见图 9-9）。

![](img/385f0ac1812333f7bf8ea10e955cbe13_603_1.png)

图 9-9 执行 for 循环后的 listA 和 listB

请回顾，这称为数据的深拷贝。

除了赋值运算符，你还可以使用关系运算符 == 和 != 来比较数组。但是，你必须意识到自己在比较什么。例如，在语句：

```
if (listA == listB)
...
```

中，表达式 listA == listB 确定 listA 和 listB 的值是否相同，从而确定 listA 和 listB 是否引用同一个数组。也就是说，该语句不确定 listA 和 listB 是否包含相同的元素（当 listA 和 listB 引用存储在不同位置的数组时）。

要确定 listA 和 listB 是否包含相同的元素（当它们引用存储在不同位置的数组时），你需要逐元素比较它们。事实上，你可以编写一个方法，如果两个 int 数组包含相同的元素，则返回 true。例如，考虑以下方法：

```
boolean areEqualArrays(int[] firstArray, int[] secondArray)
{
 if (firstArray.length != secondArray.length)
 return false;

 for (int index = 0; index < firstArray.length; index++)
 if (firstArray[index] != secondArray[index]) //the
 //corresponding elements
 return false; //are different

 return true;
}
```

现在考虑以下语句：

```
if (areEqualArrays(listA, listB))
...
```

如果数组 listA 和 listB 包含相同的元素，则表达式 areEqualArrays(listA, listB) 的值为 true；否则为 false。

## 作为方法参数的数组

就像其他对象一样，数组可以作为参数传递给方法。以下方法接受任何 int 数组作为参数，并输出每个元素中存储的数据：

```
public static void printArray(int[] list)
{
 for (int index = 0; index < list.length; index++)
 System.out.print(list[index] + " ");
}
```

像前面这样的方法处理整个数组的数据。有时，数组中的元素数量可能少于数组的长度。例如，存储学生数据的数组中的元素数量可能会随着学生退课或选课而增加或减少。在这种情况下，我们只想处理包含实际数据的数组元素。要编写处理此类数组的方法，除了将数组声明为形式参数外，我们还声明另一个形式参数来指定数组中有效元素的数量，如下面的方法所示：

```
public static void printArray(int[] list, int numOfElements)
{
 for (int index = 0; index < numOfElements; index++)
 System.out.print(list[index] + " ");
}
```

方法 printArray 的第一个参数是任意大小的 int 数组。调用方法 printArray 时，实际数组中有效元素的数量作为第二个参数传递给方法 printArray。

## 示例 9-5

为了方便访问处理一维数组的方法，我们创建类 OneDimArrayMethods 并将这些方法放在此类中。

```
// This class contains methods to manipulate data in a
// one-dimensional array.
import java.util.*;
public class OneDimArrayMethods
{
    //Method to input data and store in an int array.
    //The array to store the data and its size are passed as
    //parameters. The parameter numOfElements specifies the
    //number of elements to be read.
    public static void fillArray(int[] list, int numOfElements)
    {
        Scanner console = new Scanner(System.in);
        for (int index = 0; index < numOfElements; index++)
            list[index] = console.nextInt();
    }
    //Method to print the elements of an int array.
    //The array to be printed and the number of elements are
    //passed as parameters. The parameter numOfElements
    //specifies the number of elements to be printed.
    public static void printArray(int[] list, int numOfElements)
    {
        for (int index = 0; index < numOfElements; index++)
            System.out.print(list[index] + " ");
    }
    //Method to find and return the sum of the elements of an
    //int array. The parameter numOfElements specifies the
    //number of elements to be added.
    public static int sumArray(int[] list, int numOfElements)
    {
        int sum = 0;
        for (int index = 0; index < numOfElements; index++)
            sum = sum + list[index];
        return sum;
    }
    //Method to find and return the index of the first occurrence
    //of the largest element, if it repeats, in an int array.
    //The parameter numOfElements specifies the number of
    //elements in the array.
    public static int indexLargestElement(int[] list,
        int numOfElements)
{
 int maxIndex = 0; //Assume first element is the largest
 for (int index = 1; index < numOfElements; index++)
 if (list[maxIndex] < list[index])
 maxIndex = index;
 return maxIndex;
}
```

```
//Method to copy some or all the elements of one array
//into another array. Starting at the position specified
//by src, the elements of list1 are copied into list2
//starting at the position specified by tar. The parameter
//numOfElements specifies the number of elements of list1 to
//be copied into list2. Starting at the position specified
//by tar, list2 must have enough components to copy the
//elements of list1. The following call copies all the
//elements of list1 into the corresponding positions in
//list2: copyArray(list1, 0, list2, 0, numOfElements);
```

```
public static void copyArray(int[] list1, int src, int[] list2, int tar, int numOfElements)
{
 for (int index = src; index < src + numOfElements; index++)
 {
 list2[index] = list1[tar];
 tar++;
 }
}
```

因为类 OneDimArrayMethods 的方法是 public 和 static 的，所以可以使用类名和点运算符来调用它们。例如，如果 myList 是包含 10 个 int 类型元素的数组，则以下语句输出 myList 的元素：

```
OneDimArrayMethods.printArray(myList, myList.length);
```

正如数组可以作为参数传递给方法一样，数组的单个元素也可以作为参数传递给方法。例如，假设你有以下语句：

```
int[] list = {2, 3, 5};
```

和方法：

```
public static int sumNum(int firstNum, int secondNum)
{
 return firstNum + secondNum;
}
```

以下语句输出数组 list 中前两个元素的和：

```
System.out.println("Sum = " + sumNum(list[0], list[1]));
```

