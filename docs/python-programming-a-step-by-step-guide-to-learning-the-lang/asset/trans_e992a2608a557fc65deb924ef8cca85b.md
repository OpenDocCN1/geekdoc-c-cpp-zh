

## 5.4.5 Python Set 方法

在 Python 中，集合是内置数据结构，用于存储唯一元素。集合是可变且无序的，使用花括号 { } 或内置 set() 函数定义。以下是 Python 中可用于集合的一些常见方法：

- add(element): 向集合中添加一个元素。
- clear(): 从集合中移除所有元素。
- copy(): 返回集合的浅拷贝。
- difference(set): 返回一个集合，包含仅存在于原始集合而不在指定集合中的元素。
- difference_update(set): 从原始集合中移除存在于指定集合中的元素。
- discard(element): 如果元素存在，则从集合中移除该元素。
- intersection(set): 返回一个集合，包含原始集合和指定集合共有的元素。
- intersection_update(set): 从原始集合中移除不在指定集合中的元素。
- isdisjoint(set): 如果集合与指定集合没有共同元素，则返回 True。
- issubset(set): 如果集合的所有元素都在指定集合中，则返回 True。
- issuperset(set): 如果指定集合的所有元素都在原始集合中，则返回 True。
- pop(): 从集合中移除并返回任意一个元素。如果集合为空，则引发 KeyError。
- remove(element): 从集合中移除一个元素。如果元素不在集合中，则引发 KeyError。
- symmetric_difference(set): 返回一个集合，包含存在于原始集合或指定集合中但不同时存在于两者中的元素。
- symmetric_difference_update(set): 将指定集合中不在原始集合中的元素插入原始集合，并移除原始集合中存在于指定集合中的元素。
- union(set): 返回一个集合，包含原始集合和指定集合中的所有元素。
- update(set): 将指定集合中的元素添加到原始集合中。

此外，还有其他一些内置方法可用，例如 len()、min()、max() 等。

你可以使用这些方法在 Python 中对集合执行各种操作。还值得注意的是，Python 集合也支持集合推导式，这允许你使用一行代码创建一个新集合。

## 5.4.6 in 运算符

在 Python 中，in 运算符用于检查元素是否存在于序列中，例如列表、元组、集合或字符串。in 运算符返回一个布尔值，指示元素是否在序列中找到。例如，如果你有一个名为 numbers 的数字列表，并且想检查数字 5 是否在列表中，可以像下面所示使用 in 运算符。

```
numbers = [1, 2, 3, 4, 5]
if 5 in numbers:
    print("5 is in the list.")
```

## 5.4.7 Python Set 函数

在 Python 中，内置 set 函数用于对集合执行各种操作，例如检查所有元素是否满足某个条件、查找集合中的元素数量，或查找集合中的最大或最小元素。这些函数可用于任何可迭代对象，其中包括列表、元组和集合。以下是一些在 Python 程序中使用内置 set 函数的示例：

```
# using the all() function
numbers = {1, 2, 3, 4, 5}
if all(x > 0 for x in numbers):
    print("All numbers in the set are positive.")

# using the any() function
numbers = {1, 2, 3, 4, 5}
if any(x > 4 for x in numbers):
    print("There are numbers greater than 4 in the set.")
```

```
# using the len() function
numbers = {1, 2, 3, 4, 5}
print("The set has", len(numbers), "elements.")

# using the max() function
numbers = {1, 2, 3, 4, 5}
print("The largest element in the set is", max(numbers))

# using the min() function
numbers = {1, 2, 3, 4, 5}
print("The smallest element in the set is", min(numbers))
```

## 5.4.8 冻结集合

在 Python 中，冻结集合是内置不可变集合数据类型。这意味着一旦创建了冻结集合，其元素就不能被添加、移除或修改。冻结集合使用 frozenset() 内置函数定义，或通过带有 'f' 前缀的花括号定义。当你希望将集合用作字典的键或另一个集合的元素，但又不希望集合被修改时，冻结集合非常有用。以下是创建冻结集合的示例：

```
# Creating a frozen set using the frozenset() function
fruits = frozenset(["apple", "banana", "cherry"])
print(fruits) # output: frozenset({'apple', 'banana', 'cherry'})

# Creating a frozen set using a set literal
fruits = f{'apple', 'banana', 'cherry'}
print(fruits) # output: frozenset({'apple', 'banana', 'cherry'})
```

如你所见，print 语句的输出是一个 frozenset 对象。你可以在冻结集合上使用相同的集合方法，例如 union() 和 intersection()，也可以使用内置 set 函数，例如 len()、min() 和 max() 等。由于冻结集合是不可变的，创建后你不能向其中添加或移除元素，也不能修改其元素。

```
fruits.add("orange") # raises an error
fruits.remove("banana") # raises an error
fruits.clear() # raises an error
```

当你需要一个可以用作字典键或另一个集合元素的集合，但又不希望该集合被修改时，冻结集合非常有用。

## 5.5 Python 字典

在 Python 中，字典是内置数据结构，用于存储键值对，其中每个键都是唯一的。字典是可变的，这意味着在创建字典后，你可以添加、移除或修改元素。

### 5.5.1 创建字典

字典使用花括号 {} 或内置 dict() 函数定义。以下是创建字典的示例：

```
# Creating a dictionary using curly braces
person = {"name": "John", "age": 30, "city": "New York"}

# Creating a dictionary using the dict() function
person = dict(name="John", age=30, city="New York")
```

在此示例中，字典 "person" 包含三个键值对："name" 是键，"John" 是值；"age" 是键，30 是值；"city" 是键，"New York" 是值。

### 5.5.2 访问字典

在 Python 中，字典是键值对的集合，其中每个键都是唯一的。要访问字典中的值，可以在字典变量名后使用方括号 [] 中的键。例如，如果你有一个名为 "my_dict" 的字典，其中包含键 "name" 和值 "John"，可以这样访问该值：

```
my_value = my_dict["name"]
print(my_value) # Output: "John"
```

你也可以使用 get() 方法来访问值。该方法接受一个键作为参数，如果该键存在于字典中，则返回该键的值，否则返回 None（或指定的默认值）。例如：

```
my_value = my_dict.get("name")
print(my_value) # Output: "John"
```

如果你想检查键是否存在于字典中，可以使用 in 关键字。例如：

```
if "name" in my_dict:
    print("name key found")
else:
    print("name key not found")
```

它将返回 "name key found"

### 5.5.3 更新字典

在 Python 中，可以通过在字典变量名后使用方括号 [] 中的键，并为其赋予新值来更新字典的值。例如，如果你有一个名为 "my_dict" 的字典，其中包含键 "name" 和值 "John"，可以这样更新该值：

```
my_dict["name"] = "Bob"
print(my_dict) # Output: {"name": "Bob"}
```

你也可以使用 update() 方法一次更新字典中的多个键值对。该方法接受另一个字典作为参数，并将其键值对添加到原始字典中。例如：

```
new_dict = {"age": 25, "gender": "male"}
my_dict.update(new_dict)
print(my_dict) # Output: {"name": "Bob", "age": 25, "gender": "male"}
```

```
my_dict["address"] = "NYC"
print(my_dict) # Output: {"name": "Bob", "age": 25, "gender": "male", "address": "NYC"}
```

它将向字典中添加键 "address"，值为 "NYC"

