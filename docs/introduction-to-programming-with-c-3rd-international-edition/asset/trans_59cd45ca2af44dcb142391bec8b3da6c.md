

```cpp
if (number1 < number2)
{
    int temp = number1;
    number1 = number2;
    number2 = temp;
}
//
// 3. Prompt the student to answer "what is number1 - number2?"
cout << "What is " << number1 << " - " << number2 << " ? ";
int answer;
cin >> answer;
//
// 4. Grade the answer and display the result
if (number1 - number2 == answer)
{
    cout << "You are correct!\n";
    correctCount++;
}
else
    cout << "Your answer is wrong.\n" << number1 << " - " <<
    number2 << " should be " << (number1 - number2) << endl;
//
// Increase the count
count++;
}
long endTime = time(0);
long testTime = endTime - startTime;
cout << "Correct count is " << correctCount << "\nTest time is "
    << testTime << " seconds\n";
return 0;
}
```

9 - 2 等于多少？7
你答对了！
3 - 0 等于多少？3
你答对了！
3 - 2 等于多少？1
你答对了！
7 - 4 等于多少？4
你的答案错了。
7 - 4 应该是 3
7 - 5 等于多少？4
你的答案错了。
7 - 5 应该是 2
答对的数量是 3
测试时间是 201 秒

The program uses the control variable count to control the execution of the loop. count is initially 0 (line 9) and is increased by 1 in each iteration (line 45). A subtraction question is displayed and processed in each iteration. The program obtains the time before the test starts in line 10, the time after the test ends in line 48, and computes the test time in line 49.

## 5.2.4 使用用户确认控制循环

The preceding example executes the loop five times. If you want the user to decide whether to continue, you can offer a user confirmation. The template of the program can be coded as follows:

```cpp
char continueLoop = 'Y';
while (continueLoop == 'Y')
{
    // Execute the loop body once
    ...

    // Prompt the user for confirmation
    cout << "Enter Y to continue and N to quit: ";
    cin >> continueLoop;
}
```

You can rewrite Listing 5.4 with user confirmation to let the user decide whether to advance to the next question.

## 5.2.5 使用哨兵值控制循环

Another common technique for controlling a loop is to designate a special value when reading and processing a set of values. This special input value, known as a sentinel value, signifies the end of the input. A loop that uses a sentinel value to control its execution is called a sentinel-controlled loop.

Listing 5.5 gives a program that reads and calculates the sum of an unspecified number of integers. The input 0 signifies the end of the input. Do you need to declare a new variable for each input value? No. Just use a variable named data (line 8) to store the input value and use a variable named sum (line 12) to store the total. When a value is read, assign it to data (lines 9, 10, and add it to sum (line 15) if it is not zero.

### 清单 5.5 SentinelValue.cpp

```cpp
1 #include <iostream>
2 using namespace std;
3
4 int main()
5 {
6     cout << "Enter an integer (the input ends " <<
7         "if it is 0): ";
8     int data;
9     cin >> data;
10
11    // Keep reading data until the input is 0
12    int sum = 0;
13    while (data != 0)
14    {
15        sum += data;
16
17        // Read the next data
18        cout << "Enter an integer (the input ends " <<
19            "if it is 0): ";
20        cin >> data;
21    }
22
23    cout << "The sum is " << sum << endl;
24
25    return 0;
26 }
```

显示结果

![](img/ee1edca5e149dc7b6a059a942086b278_189_0.png)

```
Enter an integer (the input ends if it is 0): 2 <Enter>
Enter an integer (the input ends if it is 0): 3 <Enter>
Enter an integer (the input ends if it is 0): 4 <Enter>
Enter an integer (the input ends if it is 0): 0 <Enter>
The sum is 9
```

![](img/ee1edca5e149dc7b6a059a942086b278_189_1.png)

| 行号 | data | sum | 输出 |
| :--- | :--- | :--- | :--- |
| 9 | 2 | | |
| 12 | | 0 | |
| 迭代 1 { | | | |
| 15 | | 2 | |
| 20 | 3 | | |
| 迭代 2 { | | | |
| 15 | | 5 | |
| 20 | 4 | | |
| 迭代 3 { | | | |
| 15 | | 9 | |
| 20 | 0 | | |
| 23 | | | 和为 9 |

If data is not 0, it is added to the sum (line 15) and the next items of input data are read (lines 18-20). If data is 0, the loop terminates. The input value 0 is the sentinel value for this loop. Note that if the first input read is 0, the loop body never executes, and the resulting sum is 0.

![](img/ee1edca5e149dc7b6a059a942086b278_189_2.png)

## 注意

Don't use floating-point values for equality checking in a loop control expression. Because floating-point values are approximations for some values, using them can result in imprecise counter values and inaccurate results.

### 数值错误

```
double item = 1; double sum = 0;
while (item != 0.0) // No guarantee item will be 0
{
    sum += item;
    item -= 0.1;
}
cout << "sum = " << sum << endl;
```

Variable item starts with 1 and is reduced by 0.1 each time the loop body is executed. The loop should terminate when item becomes 0. However, there is no guarantee that item will be exactly 0, because the floating-point arithmetic is approximated. This loop seems fine, but actually, it is an infinite loop.

## 5.2.6 输入和输出重定向

In the preceding example, if you have a lot of data to enter, it would be cumbersome to type from the keyboard. You may store the data separated by whitespaces in a text file, say input.txt, and run the program using the following command:

```
SentinelValue.exe < input.txt
```

This command is called input redirection. The program takes the input from the file input.txt rather than having the user type the data from the keyboard at runtime. Suppose the contents of the file are

```
2 3 4 5 6 7 8 9 12 23 32
23 45 67 89 12 34 35 3 1 2 4 0
```

The program should store sum to be 518. Note that SentinelValue.exe can be obtained using the command-line compiler command:

```
g++ SentinelValue.cpp -o SentinelValue.exe
```

Similarly, output redirection can send the output to a file rather than displaying it on the console. The command for output redirection is as follows:

```
SentinelValue.exe > output.txt
```

Input and output redirection can be used in the same command. For example, the following command gets input from input.txt and sends output to output.txt:

```
SentinelValue.exe < input.txt > output.txt
```

Run the program to see what contents are in output.txt.

## 5.2.7 从文件读取所有数据

Listing 4.11 reads three numbers from the data file. If you have many numbers to read, you will have to write a loop to read all of them. If you don't know how many numbers are in the file and want to read them all, how do you know the end of file? You can invoke the eof() function on the input object to detect it. Listing 5.6 revises Listing 4.10 SimpleFileInput.cpp to read all numbers from the file numbers.txt.

### 清单 5.6 ReadAllData.cpp

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
  // Open a file
  ifstream input("score.txt");

  double sum = 0;
  double number;
  while (!input.eof()) // Continue if not end of file
  {
    input >> number; // Read data
    cout << number << " "; // Display data
    sum += number;
  }

  input.close();

  cout << "\nSum is " << sum << endl;

  return 0;
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_191_0.png)

```
95 56 34
Sum is 185
```

The program reads data in a loop (lines 12–17). Each iteration of the loop reads one number. The loop terminates when the input reaches the end of file. When there is nothing more to read, eof() returns true. For this program to work correctly, there shouldn’t be any blank characters after the last number in the file. In Chapter 13, we will discuss how to improve the program for handling the unusual cases of blank characters after the last number in the file.

### 5.1 分析以下代码。在点 A、点 B 和点 C 处，count < 100 总是为真、总是为假，还是有时为真有时为假？

```
int count = 0;
while (count < 100)
{
    // Point A
    cout << "Welcome to C++!\n";
    count++;
    // Point B
}
// Point C
```

### 5.2 如果在清单 5.3 的第 14 行将 guess 初始化为 0，有什么问题？

### 5.3 以下循环体重复多少次？每个循环的输出是什么？

```
int i = 1;
while (i < 10)
if (i % 2 == 0)
cout << i << endl;
```
(a)

```
int i = 1;
while (i < 10)
if (i % 2 == 0)
cout << i++ << endl;
```
(b)

```
int i = 1;
while (i < 10)
if (i++ % 2 == 0)
cout << i << endl;
```
(c)

