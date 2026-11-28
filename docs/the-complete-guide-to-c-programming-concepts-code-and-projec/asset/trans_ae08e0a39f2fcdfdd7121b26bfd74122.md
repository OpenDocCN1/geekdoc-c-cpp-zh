

### 解释：

- 该函数选择中间元素作为基准，并递归对列表的左右分区进行排序。

## 步骤 3：搜索算法

搜索算法用于在数据集中查找特定元素。我们将实现两种常见的搜索算法。

### 1. 线性搜索

线性搜索会逐个检查列表中的每个元素，直到找到目标值。

```python
def linear_search(data, target):
    for i, value in enumerate(data):
        if value == target:
            return i  # Return index of the target element
    return -1  # Return -1 if the target is not found
```

### 解释：

- 该函数遍历每个元素，如果找到目标则返回索引。如果未找到目标，则返回 -1。

### 2. 二分查找

二分查找适用于已排序的数据，通过反复将搜索区间对半分割来工作。它将目标值与中间元素进行比较，并根据比较结果排除剩余元素的一半。

```python
def binary_search(data, target):
    low = 0
    high = len(data) - 1
    while low <= high:
        mid = (low + high) // 2
        if data[mid] == target:
            return mid  # Return index of the target element
        elif data[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return -1  # Return -1 if the target is not found
```

### 解释：

- 该函数反复将列表分为两半，并根据与中间元素的比较结果调整搜索边界（low 和 high）。

## 步骤 4：用户界面 (UI)

为了使应用程序更加用户友好，我们将实现一个简单的菜单驱动界面，允许用户选择排序或搜索算法并输入所需数据。

```python
def display_menu():
    print("\nData Sorting and Searching Application")
    print("1. Sort Data")
    print("2. Search Data")
    print("3. Exit")
    choice = input("Enter your choice (1/2/3): ")
    return choice
```

```python
def main():
    data = get_data()

    while True:
        choice = display_menu()

        if choice == '1':
            print("Sorting Algorithms:")
            print("1. Bubble Sort")
            print("2. Selection Sort")
            print("3. Insertion Sort")
            print("4. Merge Sort")
            print("5. Quick Sort")
            sort_choice = input("Choose a sorting algorithm (1/2/3/4/5): ")
            if sort_choice == '1':
                sorted_data = bubble_sort(data.copy())
            elif sort_choice == '2':
                sorted_data = selection_sort(data.copy())
            elif sort_choice == '3':
                sorted_data = insertion_sort(data.copy())
            elif sort_choice == '4':
                sorted_data = merge_sort(data.copy())
            elif sort_choice == '5':
                sorted_data = quick_sort(data.copy())
            else:
                print("Invalid choice!")
                continue
            print(f"Sorted Data: {sorted_data}")
        elif choice == '2':
            print("Searching Algorithms:")
            print("1. Linear Search")
            print("2. Binary Search (Requires sorted data)")
            search_choice = input("Choose a searching algorithm (1/2): ")
            target = int(input("Enter the number to search: "))
            if search_choice == '1':
                result = linear_search(data, target)
                if result != -1:
                    print(f"Element found at index {result}")
                else:
                    print("Element not found")
```

## 第 12 章：附录

### 重要标准库函数

Python 的标准库是其最强大的功能之一。它提供了丰富的内置模块和函数，使您无需从头编写大量代码即可完成常见任务。以下是 Python 标准库中一些最常用函数的详细指南。

### 1. math 模块

math 模块提供了在各种应用中经常使用的数学函数，范围从基本算术到复杂的数学计算。

- math.sqrt(x) : 返回数字 x 的平方根。

```python
import math
print(math.sqrt(16))  # Output: 4.0
```

- math.factorial(x) : 返回数字 x 的阶乘。

```python
import math
print(math.factorial(5))  # Output: 120
```

- math.sin(x)、math.cos(x)、math.tan(x) : 返回 x 的正弦、余弦和正切值（以弧度为单位）。

```python
import math
print(math.sin(math.pi / 2))  # Output: 1.0
```

### 2. os 模块

os 模块允许您与操作系统交互、执行文件操作并操作环境。

- os.listdir(path) : 返回指定目录路径中的文件和目录列表。

```python
import os
print(os.listdir('.'))  # List files in the current directory
```

- os.rename(old_name, new_name) : 重命名文件或目录。

```python
import os
os.rename('old.txt', 'new.txt')
```

- os.remove(path) : 删除指定路径下的文件。

```python
import os
os.remove('file.txt')
```

### 3. random 模块

random 模块提供了生成随机数和从序列中随机选择项目的函数。

- random.randint(a, b) : 返回 a 和 b 之间的随机整数。

```python
import random
print(random.randint(1, 10))  # Output: Random number between 1 and 10
```

- random.choice(sequence) : 从序列中返回随机选择的元素。

```python
import random
fruits = ['apple', 'banana', 'cherry']
print(random.choice(fruits))  # Randomly selects a fruit from the list
```

- random.shuffle(sequence) : 随机打乱列表的元素。

```python
import random
cards = [1, 2, 3, 4, 5]
random.shuffle(cards)
print(cards)  # Output: [4, 1, 3, 2, 5] (shuffled list)
```

### 4. datetime 模块

datetime 模块用于处理日期和时间。

- datetime.datetime.now() : 返回当前本地日期和时间。

```python
import datetime
print(datetime.datetime.now())  # Output: Current date and time
```

- datetime.datetime.strptime(date_string, format) : 将字符串转换为 datetime 对象。

```python
import datetime
date_str = '2024-12-03'
date_obj = datetime.datetime.strptime(date_str, '%Y-%m-%d')
print(date_obj)  # Output: 2024-12-03 00:00:00
```

- datetime.datetime.timedelta(days=n) : 返回表示 n 天持续时间的 timedelta 对象。

```python
import datetime
today = datetime.datetime.now()
tomorrow = today + datetime.timedelta(days=1)
print(tomorrow)  # Output: Current date + 1 day
```

### 5. sys 模块

sys 模块提供对解释器使用或维护的一些变量的访问。

- sys.argv : 传递给脚本的命令行参数列表。

```python
import sys
print(sys.argv)  # Output: List of command-line arguments
```

- sys.exit() : 退出 Python 程序。

```python
import sys
sys.exit("Exiting the program.")  # Output: Program stops with the message
```

- sys.version : 显示 Python 解释器的版本。

```python
import sys
print(sys.version)  # Output: Python version information
```

### 6. json 模块

json 模块用于解析 JSON（JavaScript 对象表示法）数据，这种数据常用于应用程序之间的数据交换。

- json.dump(obj, file) : 将 Python 对象序列化为 JSON 格式的字符串并写入文件。

```python
import json
data = {'name': 'Alice', 'age': 30}
with open('data.json', 'w') as f:
    json.dump(data, f)
```

- json.load(file) : 将文件中的 JSON 格式字符串反序列化为 Python 对象。

```python
import json
with open('data.json', 'r') as f:
    data = json.load(f)
    print(data)  # Output: {'name': 'Alice', 'age': 30}
```

### 7. re 模块

re 模块提供用于处理正则表达式的函数，允许在字符串中进行模式匹配。

- re.search(pattern, string) : 在字符串中搜索模式的第一个匹配项。

```python
import re
result = re.search(r'\d+', 'The number is 123')
print(result.group())  # Output: 123
```

- re.sub(pattern, replacement, string) : 将字符串中模式的出现替换为替换字符串。

```python
import re
result = re.sub(r'\d+', 'X', 'The number is 123')
print(result)  # Output: The number is X

