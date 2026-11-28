

## 程序 12-8（续）

```
char lookUp[S_LENGTH]; // For user input
char *strPtr = NULL; // Result from strstr

// Get user input
cout << "\tProduct Database\n\n";
cout << "Enter a product number to search for: ";
cin.getline(lookUp, S_LENGTH);

// Search for the string
int index = 0;
while(index < N_ITEMS)
{
   strPtr = strstr(prods[index], lookUp);
   if (strPtr != NULL)
      break;
   index++;
}

// Output the result of the search
if (strPtr == NULL)
   cout << "No matching product was found.\n";
else
   cout << prods[index] << endl;

return 0;
}
```

### 以粗体显示示例输入的程序输出
产品数据库

输入要搜索的产品：CD257[回车]
CD257 CD 播放器

### 以粗体显示其他示例输入的程序输出
产品数据库

输入要搜索的产品：CS[回车]
CS109 车载立体声

### 以粗体显示其他示例输入的程序输出
产品数据库

输入要搜索的产品：AB[回车]
未找到匹配的产品。

在程序 12-8 中，第 29–36 行的循环遍历数组中的每个 C 字符串，调用以下语句：

```
strPtr = strstr(prods[index], lookUp);
```

strstr 函数在 prods[index] 引用的字符串中搜索用户输入的名称（存储在 lookUp 中）。如果在 prods[index] 中找到 lookUp，则函数返回其地址。在这种情况下，以下 if 语句会导致循环终止：

```
if (strPtr != NULL)
    break;
```

循环外部，以下 if-else 语句确定用户输入的字符串是否在数组中找到。如果没有，它会通知用户未找到匹配的产品。否则，将显示产品编号和描述：

```
if (strPtr == NULL)
    cout << "No matching product was found.\n";
else
    cout << prods[index] << endl;
```

## 检查点

- 12.1 为以下每个函数编写简短描述：
  - A) strlen
  - B) strcat
  - C) strcpy
  - D) strncpy
  - E) strcmp
  - F) strstr

- 12.2 以下程序段将显示什么？
  ```
  char dog[] = "Fido";
  cout << strlen(dog) << endl;
  ```

- 12.3 假设常量 SIZE 的值为 16。以下程序段将显示什么？
  ```
  char string1[SIZE] = "Have a ";
  char string2[] = "nice day";
  strcat(string1, string2);
  cout << string1 << endl;
  cout << string2 << endl;
  ```

- 12.4 编写一条语句，将字符串 "Beethoven" 复制到数组 composer 中。

- 12.5 完成后，以下程序骨架将在数组 place 中搜索字符串 "Windy"。如果 place 包含 "Windy"，程序将显示消息 "Windy found."；否则，它将显示 "Windy not found."。
  ```
  #include <iostream>
  // include any other necessary header files
  int main()
  {
      char place[] = "The Windy City";
      // Complete the program. It should search the array place
      // for the string "Windy" and display the message "Windy
      // found" if it finds the string. Otherwise, it should
      // display the message "Windy not found."
  }
  ```

- 12.6 指出以下 strcmp 函数调用将返回 0、负数还是正数。如有必要，请参阅附录 A 中的 ASCII 表。

  A) strcmp("ABC", "abc");
  B) strcmp("Jill", "Jim");
  C) strcmp("123", "ABC");
  D) strcmp("Sammy", "Sally");

- 12.7 完成以下程序骨架中的 if 语句。
  ```
  #include <iostream>
  using namespace std;

  int main()
  {
      const int LENGTH = 20;
      char iceCream[LENGTH];
      cout << "What flavor of ice cream do you like best? ";
      cin >> iceCream;
      cout << "Chocolate, Vanilla, or Pralines and Pecan? ";
      cin.getline(iceCream, LENGTH);
      cout << "Here is the number of fat grams for a half ";
      cout << "cup serving:\n";
      //
      // Finish the following if-else statement
      // so the program will select the ice cream entered
      // by the user
      //
      if
      // /* insert your code here */
      cout << "Chocolate: 9 fat grams.\n";
      else if (/* insert your code here */)
      cout << "Vanilla: 10 fat grams.\n";
      else if (/* insert your code here */)
      cout << "Pralines and Pecan: 14 fat grams.\n";
      else
      cout << "That's not one of our flavors!\n";

      return 0;
  }
  ```

## 12.3 数字与字符串之间的转换

**概念：** C++ 库提供了可用于将数字的字符串表示转换为数值形式以及反之亦然的类。

存储为字符串的数字与存储为数值的数字之间存在差异。字符串 "2679" 不是一个数字：它是构成数字 2679 各个位字符的 ASCII 码序列。由于字符串 "2679" 不是数字，编译器不允许对其应用加法、乘法和除法等算术运算。表示数字的字符串必须首先转换为数值形式，然后才能与算术运算符一起使用。

数字的字符串表示在计算中自然出现，最常见于数字的输入和输出。当用户在键盘上输入数字时，数字以用户键入的字符（数字）序列的字符串形式输入。在 C++ 中，此类数字通常通过流提取运算符 >> 读取。该运算符在将数字存储到数值类型变量之前会根据需要自动执行转换。在输出期间，由流输出运算符 << 执行从数值到字符串的反向转换。

有时，需要将已作为 C 字符串或 string 对象存储在内存中的字符串（如 "2679"）转换为数值形式。也有时，需要将已以数值形式存储在内存中的数字转换为其字符串表示。C++ 有两个类，ostrstream 和 istringstream，可用于执行字符串/数值转换。类 ostrstream 是 ostream 类（cout 所属的类）的子类，并使用流插入运算符 << 将数值转换为字符串。ostrstream 类型的对象的工作方式与 cout 和文件对象相同，只不过 ostrstream 将其数据写入其内部包含的 string 对象，而不是写入屏幕或文件。每次在 ostrstream 对象上使用 << 时，它都会执行必要的数值到字符串转换，并将结果追加到其字符串的末尾。除了支持 ostream 类的所有成员函数和运算符外，ostrstream 对象还支持表 12-2 所示的 str 成员函数。

![](img/9245f44394d422ccff065269d9e9978e_832_0.png)

istringstream 类派生自 istream。它内部包含一个 string 对象，该对象充当可以“读取”的输入流。输入流可以在创建对象时由 istringstream 构造函数设置，也可以在对象创建后通过调用 str(string &s) 函数设置。流提取运算符 >> 从封闭字符串中读取，并在必要时将字符串转换为数值。istringstream 的成员函数也列在表 12-2 中。必须在程序中包含 sstream 头文件才能使用这些类。

### 表 12.2 ostrstream 和 istringstream 类的成员函数

| 成员函数 | 描述 |
|---|---|
| `istringstream(string s)` | `istringstream` 的构造函数：设置对象的输入流初始值。<br>示例：`istringstream istr("50 64 28");` |
| `ostrstream(string s)` | `ostrstream` 的构造函数：设置对象的输出流初始值。<br>示例：`ostrstream ostr("50 64 28");` |
| `string str()` | 返回 `ostrstream` 或 `istringstream` 对象中包含的字符串。<br>示例：`string s = istr.str();`<br>`string os = ostr.str();` |
| `void str(string &s)` | 设置作为对象输入或输出流的字符串。<br>示例：`ostr.str("50 64 28");`<br>`istr.str("50 64 28");` |

