

| 方法 | 描述 |
| :--- | :--- |
| os.chdir(path) | 将当前工作目录更改为指定路径。 |
| os.getcwd() | 返回表示当前工作目录的字符串。 |
| os.listdir(path) | 返回指定目录中的文件名列表（如果未指定路径，则默认使用当前工作目录）。 |
| os.scandir(path) | 返回一个表示指定目录中条目的 DirEntry 对象迭代器（类似于 listdir()，但速度更快，并提供每个条目的更多信息）。 |
| os.makedirs(path) | 递归创建目录，包括任何不存在的中间目录。 |
| os.removedirs(path) | 递归删除目录，包括任何现在为空的中间目录。 |
| os.stat(path) | 作为 stat_result 对象返回有关指定文件或目录的信息。 |
| os.path.isdir(path) | |

### 9.8 总结

在本章中，我们深入探讨了数据文件的主题。我们介绍了在 Python 中处理文件和目录的各种技术，以及每种方法的实际应用。主题包括创建和打开文件、以读取和写入等不同模式进行操作，以及重命名、删除、创建目录、更改目录和删除目录的方法。

### 复习问题

- 1. Python 中的文件是什么？
- 2. 如何在 Python 中打开文件，有哪些可用模式？
- 3. Python 文件处理中读取模式和写入模式有什么区别？
- 4. 如何在 Python 中读取文件的内容？
- 5. 如何在 Python 中将数据写入文件？
- 6. Python 文件处理中写入模式和追加模式有什么区别？
- 7. 如何在 Python 中关闭文件？
- 8. Python 中的 os 模块是什么，如何用于文件处理？
- 9. 如何在 Python 中重命名文件？
- 10. 如何在 Python 中删除文件？
- 11. 以下哪项不是 Python 中的文件处理方法？
  - (a) open()
  - (b) close()
  - (c) read()
  - (d) writelines()
- 12. 关于 Python 中的目录，以下哪项是正确的？
  - (a) 目录只能包含文件而不能包含其他目录
  - (b) Python 中的 os 模块可用于创建和删除目录
  - (c) Python 中的目录不能嵌套
  - (d) Python 中的目录只能在根目录中创建

## 类和对象

- 重点
  - 面向对象编程方法论
  - 设计类
  - 创建对象
  - 访问属性
  - 内置类属性
  - 垃圾回收

面向对象编程（OOP）是一种围绕对象概念的编程方法论，对象是类的实例。在 Python 中，你可以使用 OOP 来创建封装数据和行为的类。类定义了该类对象将具有的属性和方法。属性是对象的数据或特性，而方法是对象可以执行的函数或行为。

要在 Python 中创建类，请使用 "class" 关键字，后跟类名和冒号。在类中，你使用实例变量和实例方法来定义属性和方法。实例变量是特定于类中每个对象的变量，而实例方法是可以在类中每个对象上调用的方法。

在 Python 中，你还可以使用继承来创建从父类继承属性和方法的子类。这允许你重用代码并创建共享常见行为的类层次结构。Python 中的 OOP 可用于创建复杂的程序和库，以及模拟现实世界中的对象和系统。

### 面向对象编程方法论：

- 类：用于创建具有相似属性和行为的对象的蓝图或模板。
- 对象：类的实例，具有自己的一组属性和方法。
- 继承：一种基于现有类创建新类的方式，继承其属性和方法。
- 多态：对象根据上下文采用不同形式或以不同方式行为的能力。
- 封装：隐藏对象内部细节，仅通过方法暴露必要信息的做法。
- 抽象：通过隐藏不必要的细节来降低复杂性的过程，使你能够专注于对象或系统的基本特征。

类和对象是 Python 中面向对象编程（OOP）的基本构建块。

类是创建对象的蓝图或模板，可以包含数据（属性）和作用于该数据的代码（方法）。类提供了一种结构化相似对象的数据和行为的方法，从而更轻松地创建和管理这些对象。

对象是类的实例，在运行时创建，具有自己的一组属性和方法。对象用于模拟现实世界实体及其行为，从而更轻松地在程序中表示和操作复杂的数据和逻辑。

在 Python 中，你可以使用 class 关键字定义类，后跟类名，然后在代码块中编写类定义。你可以定义类的属性和方法，当你从类中创建对象时，它将继承该类中定义的所有属性和方法。

下面是一个简单示例，用于说明 Python 中类和对象的概念：

```
class Car:
    def __init__(self, make, model, year):
        self.make = make
        self.model = model
        self.year = year

    def honk(self):
        print("Beep beep!")

# Create an object of the Car class
my_car = Car("Toyota", "Camry", 2020)

# Access attributes of the object
print(my_car.make)
print(my_car.model)
print(my_car.year)

# Call a method of the object
my_car.honk()
```

在此示例中，我们定义了一个具有三个属性（make、model 和 year）以及一个方法（honk）的 Car 类。然后我们从 Car 类创建一个名为 my_car 的对象，并访问其属性和调用其方法。

### 10.1 设计类

在 Python 中，类用于定义可用于模拟现实世界对象及其行为的自定义数据结构。类使用 class 关键字定义，后跟类名和冒号。类的主体是缩进的，可以包含方法（与类关联的函数）和属性（与类关联的数据）。

下面是 Python 中类的简单示例：

### Code 10.1 在 Python 中设计类

```
class Dog:
    def __init__(self, name, breed):
        self.name = name
        self.breed = breed

    def bark(self):
        print("Woof!")
```

在此示例中，Dog 类具有两个属性 name 和 breed，以及一个方法 bark()。特殊方法 __init__ 是构造函数，在创建类的新实例时调用。self 参数指类的实例，用于访问属性和方法。

### 10.2 创建对象

在 Python 中，对象是类的实例，表示现实世界实体及其行为。要创建对象，需要调用类的构造函数。构造函数是一个名为 __init__ 的特殊方法，在创建对象时自动调用。

下面是一个在 Python 中创建对象的示例：

### Code 10.2 在 Python 中创建对象

```
class Dog:
    def __init__(self, name, breed):
        self.name = name
        self.breed = breed

    def bark(self):
        print("Woof!")

dog = Dog("Rufus", "Labrador")
```

在此示例中，我们定义了一个名为 Dog 的类，带有一个接受 name 和 breed 两个参数的构造函数 __init__。然后通过调用 Dog("Rufus", "Labrador") 创建 Dog 类的一个实例。这将创建一个新对象 dog 并初始化其 name 和 breed 属性。

### Code 10.3 使用点表示法访问对象的属性

```
print(dog.name) # Outputs: "Rufus"
print(dog.breed) # Outputs: "Labrador"
```

你也可以以同样的方式调用对象的方法：

```
dog.bark() # Outputs: "Woof!"
```

这只是在 Python 中创建对象的一个简单示例。你可以定义具有多个属性、方法和继承的更复杂的类，以模拟现实世界对象及其行为。

### 10.2.1 类变量

在 Python 中，类变量是由类的所有实例（对象）共享的变量。它是在类中定义但在任何方法之外的变量。类变量使用类名而不是类的实例来访问。

类变量对于存储所有类实例共有的数据（例如默认值或常量）很有用。它们可以被类的任何实例修改，但更改对类的所有实例都可见。

### Code 10.4 类变量示例

```
class MyClass:
    class_variable = 0

    def __init__(self, instance_variable):
        self.instance_variable = instance_variable
        MyClass.class_variable += 1

    def print_variables(self):
        print(f"Instance variable: {self.instance_variable}")
        print(f"Class variable: {MyClass.class_variable}")
```

