
- 28. 关系运算符在第4章中讨论过，可以应用于`string`类型。

- 29. 在字符串中，第一个字符的位置是0，第二个字符的位置是1，以此类推。

- 30. 字符串的长度是字符串中的字符数。

- 31. 在C++中，[]称为数组下标运算符。

- 32. 要访问字符串中的单个字符，请使用数组下标运算符及其字符位置。

- 33. `string`类型包含`append`、`clear`、`compare`、`erase`、`find`、`find_first_of`、`find_first_not_of`、`insert`、`length`、`replace`、`size`、`substr`和`swap`等函数来操作字符串。这些函数在表7-1中描述。

## 练习

练习末尾括号中的数字指的是章节开头列出的学习目标。

- 1. 将以下语句标记为真或假。(1)
  - a. 以下是有效的C++枚举类型：(1)
    ```cpp
    enum romanNumerals {I, V, X, L, C, D, M};
    ```
  - b. 给定声明：
    ```cpp
    enum cars {FORD, GM, TOYOTA, HONDA};
    cars domesticCars = FORD;
    ```
    语句：
    ```cpp
    domesticCars = domesticCars + 1;
    ```
    将`domesticCars`的值设置为GM。(1, 2)
  - c. 枚举类型域中的值称为枚举常量。(1)
  - d. 枚举类型上允许的唯一算术运算是递增和递减。(2)
  - e. 可以直接从标准输入设备输入枚举类型的值。(4)
  - f. 函数可以返回枚举类型的值。(6)
  - g. 以下是C++程序同一块中的合法C++语句：(1)
    ```cpp
    enum mathStudent {BILL, JOHN, LISA, RON, CINDY, SHELLY};
    enum historyStudent {AMANDA, BOB, JACK, TOM, SUSAN};
    ```
  - h. 以下语句创建一个匿名类型：(8)
    ```cpp
    enum {A, B, C, D, F} studentGrade;
    ```
  - i. 可以将命名空间机制与扩展名为h的头文件一起使用。(10)

  - j. 假设str = "ABCD"。语句str[1] = 'a'之后，str的值为"aBCD"。(11)
  - k. 假设str = "abcd"。语句之后：
    ```cpp
    str = str + "ABCD";
    ```
    str的值为"ABCD"。(11)

- 2. 编写执行以下操作的C++语句：(1, 2, 3, 4, 5)
  - a. 定义一个枚举类型birdType，其值为PEACOCK、SPARROW、CANARY、PARROT、PENGUIN、OSTRICH、EAGLE、CARDINAL和HUMMINGBIRD。
  - b. 声明birdType类型的变量bird。
  - c. 将CANARY赋值给变量bird。
  - d. 将bird推进到列表中的下一个值。
  - e. 将bird递减到列表中的前一个值。
  - f. 输出变量bird的值。
  - g. 向变量bird输入值。

- 3. 给定：
  ```cpp
  enum currencyType {DOLLAR, POUND, FRANK, LIRA, MARK};
  currencyType currency;
  ```
  以下哪些语句是有效的？(1, 2, 3, 4, 5)
  - a. currency = DOLLAR;
  - b. cin >> currency;
  - c. currency = static_cast<currencyType>(currency + 1);
  - d. for (currency = DOLLAR; currency <= MARK; currency++)
    cout << "" << endl;

- 4. 考虑以下声明：
  ```cpp
  enum fruitType {ORANGE, APPLE, BANANA, GRAPE, STRAWBERRY, MANGO, GUAVA,
  PINEAPPLE, KIWI};
  fruitType fruit;
  ```
  回答以下问题。(1, 2, 3, 4, 5)
  - a. static_cast<int>(STRAWBERRY)的值是多少？
  - b. 以下表达式的值是多少（如果有）？
    static_cast<fruitType>(static_cast<int>(MANGO) - 2)
  - c. 以下表达式的值是多少（如果有）？
    static_cast<fruitType>(static_cast<int>(GRAPE) + 2)
  - d. 表达式BANANA < KIWI的值是多少（如果有）？
  - e. 以下代码的输出是什么（如果有）？
    ```cpp
    for (fruit = BANANA; fruit < PINEAPPLE; fruit++)
    cout << static_cast<int>(fruit) << "", "",
    cout << endl;
    ```

- 5. 假设枚举birdType如练习2中定义。编写一个C++函数，可用于向birdType类型的变量输入值。(7)

- 6. 假设枚举birdType如练习2中定义。编写一个C++函数，可用于输出birdType类型变量的值。(7)

- 7. 匿名类型有哪些缺点？(8)

- 8. 定义一个枚举类型triangleType，其值为EQUILATERAL、RIGHT、ISOSCELES和SCALENE。在定义此类型的同时，还声明triangleType类型的变量triangle。(7)

- 9. 以下程序有什么问题？(10)
  ```cpp
  #include <iostream> //Line 1
  namespace std; //Line 2
  int main() //Line 3
  { //Line 4
  cout << "*$" << endl; //Line 5
  return 0; //Line 6
  } //Line 7
  ```

- 10. 以下程序有什么问题？(10)
  ```cpp
  #include <iostream.h> //Line 1
  int main() //Line 2
  { //Line 3
  int num; //Line 4
  std::cin >> num; //Line 5
  std::cout << "num = " << num << endl; //Line 6
  return 0; //Line 7
  } //Line 8
  ```

- 11. 以下程序有什么问题？(10)
  ```cpp
  #include <iostream> //Line 1
  using namespace std; //Line 2
  int main() //Line 3
  { //Line 4
  int x; //Line 5
  std::cin >> x; //Line 6
  cout << "x = " << x << endl; //Line 7
  return 0; //Line 8
  } //Line 9
  ```

- 12. 以下程序有什么问题？(10)
  ```cpp
  #include <iostream>    //Line 1
  namespace mySpace      //Line 2
  {                      //Line 3
      const double RATE = 15.35; //Line 4
      int a;             //Line 5
  }                      //Line 6

  using namespace std;   //Line 7

  int main()             //Line 8
  {                      //Line 9
      int b;             //Line 10

      cin >> b;          //Line 11
      a = b;             //Line 12
      cout << RATE << " " << a + 2 << " " << b //Line 13
           << endl;      //Line 14

      return 0;          //Line 15
  }                      //Line 16
  ```

- 13. 以下程序有什么问题？(10)
  ```cpp
  #include <iostream>    //Line 1
  namespace aaa          //Line 2
  {                      //Line 3
      const int X = 0;   //Line 3
      double y;          //Line 4
  }                      //Line 5

  using namespace std;   //Line 5

  int main()             //Line 6
  {
      y = 34.50;         //Line 7
      cout << " X = " << X << ", y = " << y //Line 8
           << endl;      //Line 9

      return 0;
  }
  ```

- 14. 以下程序有什么问题？(10)
  ```cpp
  #include <iostream>    //Line 1
  #include <cmath>       //Line 2
  using namespace std;   //Line 3

  int main()             //Line 4
  {
      std::cout << sqrt(14.56) << endl; //Line 5
      return 0;          //Line 6
  }                      //Line 8
  ```

- 15. 考虑以下C++代码：
  ```cpp
  string str1;
  string str2;
  char ch;
  int index;
  cin >> str1;
  cin >> str2;
  cin >> index;
  ch = str1[index];
  str1[index] = str2[index];
  str2[index] = ch;
  cout << str1 << " " << str2 << endl;
  ```

  回答以下问题：(11)
  - a. 如果输入是Hello There 2，输出是什么？
  - b. 如果输入是Diamond Gold 0，输出是什么？
  - c. 如果输入是C++ Java 1，输出是什么？

- 16. 假设你有以下语句：
  ```cpp
  string str1, str2;
  cin >> str1 >> str2;
  if (str1 == str2)
      cout << str1 + "!" << endl;
  else if (str1 > str2)
      cout << str1 + " " + str2 << endl;
  else
      cout << str1 + " < " + str2 << endl;
  ```

  回答以下问题：(11)
  - a. 如果输入是Programming Project，输出是什么？
  - b. 如果输入是Summer Trip，输出是什么？
  - c. 如果输入是Winter Cold，输出是什么？

- 17. 以下程序的输出是什么？(11)
  ```cpp
  #include <iostream>
  #include <string>
  using namespace std;
  int main()
  {
      string str = "Regular exercise can reduce health insurance cost.";
      string str1;
      string str2 = "low fat diet";
      string newStr;

      string::size_type index;
      index = str.find("can");
      str1 = str.substr(0, index - 1);
      cout << str1 << endl;
      newStr = str1 + " and " + str2;
      cout << newStr << endl;
      cout << newStr.length() << endl;
      cout << str1.find("ex") << endl;
      cout << str2.find('d') << endl;

      index = str.find("health");
      newStr = str.substr(index, 17);
      cout << newStr << endl;
      cout << newStr.substr(7, 14) << endl;

      index = str.find("cost");
      cout << str.replace(index, 4, "$$$$") << endl;

      str = "$Social Media!";
      cout << str << endl;
      cout << str.length() << endl;

      str[0] = 'S';
      index = str.find('N');
      str[index] = 'M';
      cout << str << endl;
  }
  return 0;
  ```

- 18. 考虑以下语句：
  ```cpp
  string str = "Now is the time for the party!";
  ```

  以下语句的输出是什么？（假设各部分相互独立。）(11)
  - a. cout << str.size() << endl;
  - b. cout << str.substr(7, 8) << endl;
  - c. string::size_type ind = str.find('f');
     string s = str.substr(ind + 4, 9);
     cout << s << endl;
  - d. cout << str.insert(11, "best ") << endl;
  - e. str.erase(16, 14);
     str.insert(16, "to study for the exam?");
     cout << str << endl;
