

![](img/2b5b059d88b6dd261650731fcdce517a_293_0.png)

图 12-4：看看幽灵村里的所有幽灵建筑！

## 类属性

有时你可能希望为类中的每个对象实例设置相同值的属性。每次创建对象时都向类传递相同的参数是多余的。相反，你可以在类中创建一个预设属性，该类中的所有对象实例都将共享这些属性。

当多个对象共享相同的属性时，这被称为类属性。例如，我们创建的所有猫对象都归克雷格（我）所有。我可以重新查看 catClass.py 文件中的 Cat 类，创建一个名为 owner 的类属性，并将其设置为 "Craig"。

catClass.py

```python
class Cat(object):
    owner = "Craig"

    def __init__(self, name, weight):
        self.name = name
        self.weight = weight
```

如你所见，类属性在名称前不使用 self。在此示例中，owner 是类属性，而 self.name 是属性。请注意，你在 __init__() 函数之外定义类属性。

类属性的工作方式与对象中的任何其他属性相同。例如，你可以像访问普通属性一样访问类属性的值。在此示例中，要查找 Fluff 的主人，我们可以打印 fluff 对象的 owner 类属性：

catClass.py

```python
fluff = Cat("Fluff", 4.5)
print(fluff.owner)
```

打印的值应该是 "Craig"。如果我们打印 Stella 的主人，值也会相同，因为类属性在该类中的每个对象都是相同的：

```python
stella = Cat("Stella", 3.9)
print(stella.owner)
```

此处打印的值也是 "Craig"。你可以更改单个对象的类属性值。这将更改该对象的属性值，但不会更改类中其他对象的值。例如，Stella 已被我的朋友马修领养，因此我们需要将 Stella 的主人更改为 "Matthew"：

```python
stella.owner = "Matthew"
print(stella.owner)
print(fluff.owner)
```

当打印 stella 的 owner 属性时，它显示 "Matthew"，但 fluff 的主人仍然是 "Craig"。
在对 catClass.py 所做的所有更改之后，最终程序如下所示。它也可在本书资源中找到：https://www.nostarch.com/pythonwithminecraft/。

```python
class Cat(object):
    owner = "Craig"

    def __init__(self, name, weight):
        self.name = name
        self.weight = weight

    def eat(self, food):
        self.weight = self.weight + 0.05
        print(self.name + " is eating " + food)

    def eatAndSleep(self, food):
        self.eat(food)
        print(self.name + " is now sleeping...")

    def getWeightInGrams(self):
        return self.weight * 1000

fluff = Cat("Fluff", 4.5)
print(fluff.owner)
stella = Cat("Stella", 3.9)
print(stella.owner)

print(fluff.weight)
fluff.eat("tuna")
fluff.eatAndSleep("tuna")

print(fluff.getWeightInGrams())

print(fluff.name)
print(stella.name)
fluff.eat("tuna")
stella.eat("cake")
stella.owner = "Matthew"
print(stella.owner)
print(fluff.owner)
```

现在你已经了解了如何使用对象，让我们看看如何通过继承使它们更加强大。

## 理解继承

当类与其他类共享相同的方法和属性时，就会发生继承。例如，鸭子是一种鸟类。它们与其他鸟类共享相同的方法（飞行、进食等），并且与其他鸟类具有相同的属性（体重、翼展等）。因此，你可以说鸭子从鸟类类继承了它们的属性和方法。图 12-5 在图表中显示了这种关系。

![](img/2b5b059d88b6dd261650731fcdce517a_295_0.png)

图 12-5：企鹅和鸭子都是鸟类。

其他类继承的类称为超类；从超类继承的类称为子类。

继承很有用，因为它允许你在相似对象之间创建细微差别。例如，企鹅也是一种鸟类，但它们可以在水下游泳，不像大多数鸟类那样。要表示企鹅，你需要创建一个从鸟类类继承但具有适应水下游泳能力的子类。这些适应性就是你创建子类的原因：你可以保留主超类的功能，避免重新编写代码，只需在子类中添加所需的方法和属性。

### 继承类

当子类从超类继承时，子类可以使用超类的所有方法和属性。子类还可以添加额外的类和属性，而无需更改原始超类。

让我们用鸟类示例来说明这一点。首先，我们将在 IDLE 中打开一个新文件，将其命名为 `birdClass.py`，然后添加以下代码来创建一个类：

```python
class Bird(object):
    def __init__(self, name, wingspan):
        self.name = name
        self.wingspan = wingspan

    def birdcall(self):
        print("chirp")

    def fly(self):
        print("flap")
```

我们创建了一个名为 Bird 的类，但请注意 Bird 类继承自 object。object 类是所有其他类将在此基础上构建的基类。所有类都继承自 object 类，当没有其他超类可继承时，你会使用它。即使存在多个继承级别，许多类相互继承，object 类始终是最高继承级别上使用的超类。

Bird 类的 `__init__()` 方法接受两个参数来设置两个属性：鸟的名称和其翼展。它有两个方法：`birdcall()` 和 `fly()`。目前，`birdcall()` 方法只打印 "chirp"，而 `fly()` 方法只打印 "flap"。

在同一文件中，使用 Bird 类创建一个名为 `gardenBird` 的对象：

```python
gardenBird = Bird("Geoffrey", 12)
gardenBird.birdcall()
gardenBird.fly()
```

此代码将输出：

```
chirp
flap
```

现在你已经创建了超类，可以创建一个从超类继承但拥有自己方法的子类。你将在下一节中完成此操作。

### 为子类添加新方法

让我们在 birdClass.py 中添加一个名为 Penguin 的企鹅类。因为企鹅可以在水下游泳，所以你可以向 Penguin 类添加一个名为 swim() 的额外方法：

```python
class Penguin(Bird):
    def swim(self):
        print("I'm swimming")
```

当你定义子类并希望它从另一个超类而不是 object 继承时，你将要继承的超类名称放在括号中。请注意，我没有为 Penguin 类创建 __init__() 方法。原因是它从 Bird 类继承，因此它使用 Bird 类的 __init__() 方法。让我们使用该 __init__() 方法，并通过创建一只企鹅来测试 swim() 函数：

```python
sarahThePenguin = Penguin("Sarah", 10)
sarahThePenguin.swim()
```

此代码将输出以下内容：

```
swimming
```

Penguin 类也可以使用 fly() 和 birdcall() 方法，因为它从 Bird 继承了它们。

```python
sarahThePenguin.fly()
sarahThePenguin.birdcall()
```

在此示例中，输出将如下所示：

```
flap
chirp
```

但是，flap 和 chirp 对企鹅来说没有意义，因为企鹅不会飞，它们的鸟鸣声更像呱呱声！我们将在第 278 页的“重写方法和属性”中学习如何重写继承的方法并修复此问题。

但首先，让我们回到 Minecraft，使用继承创建一些新的幽灵建筑。

### 任务 #72：幽灵旅馆

房屋和旅馆都是建筑物：它们都有门、窗户、房间、楼梯和墙壁。旅馆只是带有阳台、许多房间和漂亮入口的花哨房屋。

你如何使用已经为幽灵房屋创建的代码来编程一些幽灵旅馆？建筑物的基本结构是相同的。因此，假设唯一的区别是幽灵旅馆有额外的方法来在房间内创建地毯，并在建筑物边缘添加花朵。这意味着幽灵旅馆类可以继承幽灵房屋类的所有方法。然后，幽灵旅馆类只需要两个额外的方法来处理地毯和花朵。

在 IDLE 中，创建一个新文件，并将其保存为 classes 文件夹中的 ghostHotel.py。将 ghostHouse.py 程序中 Building 类的代码复制并粘贴到该文件中。

创建一个名为 FancyBuilding 的新类，它继承自 Building 类。FancyBuilding 类应该有一个名为 upgrade() 的新方法，该方法在建筑物内部添加地毯，并在墙壁周围添加花朵。清单 12-5 显示了我为 upgrade() 方法编写的代码，但请随意自定义你的旅馆。

ghostHotel.py

```python
# Create a FancyBuilding class here

def upgrade(self):
    # Carpet
    mc.setBlocks(self.x + 1, self.y, self.z + 1,
                 self.x + self.width - 1, self.y, self.z + self.depth - 1,
                 35, 6)

    # Flowers
    mc.setBlocks(self.x - 1, self.y, self.z - 1,
                 self.x - 1, self.y, self.z + self.depth + 1,
                 37)
    mc.setBlocks(self.x - 1, self.y, self.z - 1,
                 self.x + self.width + 1, self.y, self.z - 1,
                 37)
    mc.setBlocks(self.x + self.width + 1, self.y, self.z - 1,
                 self.x + self.width + 1, self.y, self.z + self.depth + 1,
                 37)
    mc.setBlocks(self.x - 1, self.y, self.z + self.depth + 1,
                 self.x + self.width + 1, self.y, self.z + self.depth + 1,
                 37)

    # Create an instance of the FancyBuilding class
    # Call the build() and upgrade() methods
```

# 清单 12-5：FancyBuilding 类的一个方法，用于向建筑物添加地毯和花朵

创建类并添加新方法后，创建 FancyBuilding 类的一个实例并将其命名为 ghostHotel。使用 build() 方法构建幽灵旅馆，然后使用 upgrade() 方法添加额外内容。

图 12-6 显示了我花哨的幽灵旅馆。

