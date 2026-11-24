

```
product = {
    'name': 'Ray-Ban Wayfarer Sunglasses',
    'unit_price': 112.99,
    'taxable': True,
    'in_stock': 10,
    'models': ['Black', 'Tortoise']
}
```

接下来，让我们看看如何显示字典数据。你可以使用简单的 `dictionary_name[key]` 语法来仅打印每个键的值。例如，使用上一个产品示例，这段代码的输出为：

```
print(product['name'])
print(product['unit_price'])
print(product['taxable'])
print(product['in_stock'])
print(product['models'])
```

... 将是：

```
Ray-Ban Wayfarer Sunglasses
112.99
True
10
['Black', 'Tortoise']
```

你可以为每个 `print` 语句添加一些描述性文本，后跟逗号和代码，来让输出更丰富。你也可以遍历列表，将每个型号打印在单独一行上。如果需要，还可以使用 f-string 来格式化任何数据。例如，下面是上面所示 `print()` 语句的一个变体：

```
product = {
    'name': 'Ray-Ban Wayfarer Sunglasses',
    'unit_price': 112.99,
    'taxable': True,
    'in_stock': 10,
    'models': ['Black', 'Tortoise']
}
print('Name: ', product['name'])
print('Price: ', f"${product['unit_price']:.2f}")
print('Taxable: ', product['taxable'])
print('In Stock: ', product['in_stock'])
print('Models: ')
for model in product['models']:
    print(" " * 10 + model)
```

这段代码的输出如下：

```
Name: Ray-Ban Wayfarer Sunglasses
Price: $112.99
Taxable: True
In Stock: 10
Models: Black
        Tortoise
```

代码最后一行中的 `" " * 10` 表示打印十次空格（" "）。换句话说，缩进十个空格。如果你在引号之间不放入恰好一个空格，就得不到 10 个空格。你会得到引号之间内容的 10 个副本，这也意味着如果引号之间什么都不放，你将什么都得不到。

## 使用神秘的 fromkeys 和 setdefault 方法

Python 中的数据字典提供两个名为 `fromkeys()` 和 `setdefault()` 的方法，这两个方法常让 Python 学习者一头雾水——这也难怪，因为不容易找到它们的实际应用场景。不过我们会尝试讲解，至少向你展示如果在代码中使用这些方法，会得到什么样的结果。

`fromkeys()` 方法使用以下语法：

```
newdictionaryname = dict(iterable[, value])
```

将 `newdictionary` 名称替换为你想为新字典起的任何名称。它不必是像 `product` 这样的通用名称。它可以是唯一标识产品的东西，例如特定于你自己业务的 UPC（通用产品代码）或 SKU（库存单位）。

将 `iterable` 部分替换为任何可迭代对象——即代码可以遍历的东西，一个简单的列表即可。`value` 部分是可选的。如果省略，字典中的每个键都将获得 `None` 值，这只是 Python 表示“此字典中尚未为该键分配任何值”的方式。

下面是一个示例，我们创建了一个新字典 `DWC001`（假设这是我们库存中某个产品的 SKU）。我们给它提供了一个用方括号括起来、逗号分隔的键名列表，这使其成为 Python 中定义良好的列表。我们没有为 `value` 提供任何内容。然后代码会打印新字典。如你所见，代码的最后一行打印了字典，其中包含指定的键名，每个键的值均为 None。

```
DM0001 = dict.fromkeys(['name', 'unit_price', 'taxable', 'in_stock', 'models'])
print(DM0001)
{'name': None, 'unit_price': None, 'taxable': None, 'in_stock': None, 'models': None}
```

现在，假设你不想输入所有那些键名。你只想使用其他字典中已有的相同键。在这种情况下，你可以使用 dictionary.keys() 作为键名的可迭代列表，前提是 dictionary 指的是程序中已存在的另一个字典。例如，在下面的代码中，我们创建了一个名为 product 的字典，其中有一些键名，但值没有具体内容。然后我们使用 DM0001 = dict.fromkeys(product.keys()) 创建了一个名为 DM0001 的新字典，它与通用 product 字典具有相同的键。我们在 dict.fromkeys(product.keys()) 行中没有指定任何值，因此新字典中的每个键的值都将设置为 None。

```
# Create a generic dictionary named product.
product = {
    'name': None,
    'unit_price': 0,
    'taxable': True,
    'in_stock': 0,
    'models': []
}
# Create a dictionary named DM0001 that has the same keys as product.
DM0001 = dict.fromkeys(product.keys())
# show what's in the new dictionary.
print(DM0001)
```

最后的 print() 语句显示了新字典的内容。你可以看到它具有与 product 字典相同的所有键，每个值均设置为 None。

```
{'name': None, 'unit_price': None, 'taxable': None, 'in_stock': None, 'models': None}
```

`.setdefault()` 方法允许你向字典添加带有预定义值的新键。不过，它只添加新键和值。它不会更改现有键的值，即使该键的值为 None。因此，如果你先定义了字典，然后后来想添加另一个属性:值对，但仅添加到尚未具有该属性的字典中，这可能会派上用场。

图 4-13 展示了一个示例，我们使用与 product 字典相同的键创建了 DWCO01 字典。字典创建后，setdefault('taxable', True) 会添加一个名为 taxable 的键并将其值设置为 True——但仅当该字典中不存在名为 taxable 的键时才会添加。它还会添加一个名为 reorder_point 的键并将其值设置为 10，同样，仅当该键不存在时才会添加。

如你从代码输出中所见，在执行 fromkeys 和 setdefault 操作后，新字典具有与 product 字典相同的所有键，外加一个新的键值对 reorder_point:10，这是由第二个 setdefault 添加的。不过，该输出中的 taxable 键仍然是 None，因为 setdefault 不会更改现有键的值。它只会将带有默认值的新键添加到不已有该键的字典中。

```
>>> product = ...dictionary for product name product...
{'name': None,
 'unit_price': None,
 'quantity': 0,
 'in_stock': True,
 'models': None}
>>> # Create a dictionary for another SKU & DWCO01
DWCO01 = dict.fromkeys(product.keys(), None)
DWCO01['name'] = 'Ultimate Widget'
DWCO01['unit_price'] = 34.99
DWCO01['quantity'] = 1
DWCO01.setdefault('reorder_point', 100)
DWCO01.setdefault('taxable', True)
>>> print(DWCO01)
{'name': 'Ultimate Widget', 'unit_price': 34.99,
 'quantity': 1, 'in_stock': True, 'models': None,
 'reorder_point': 100, 'taxable': True}
>>> print(DWCO01)
# Change the taxable field from None to True
print("taxable" after fromkeys() and setdefault())
print(DWCO01['taxable'])
# While the dictionary after changing taxable to true
print(DWCO01)
{'name': 'None', 'unit_price': None, 'taxable': None, 'in_stock': None, 'models': None, 'reorder_point': 100}
{'name': 'None', 'unit_price': None, 'taxable': True, 'in_stock': None, 'models': None, 'reorder_point': 100}
FIGURE 4-13: Experimenting with fromkeys and setdefault.
```

那么，如果你确实想将 taxable 的默认值设置为 True 而不是 None 呢。简单的解决方案是使用标准语法 dictionaryname[key] = newvalue，将现有 taxable 键的值从 None 改为 True。图 4-13 中的第二个输出证明，以这种方式更改键的值是有效的。

## 嵌套字典

到现在，你可能已经意识到，你编写的任何程序可能都需要多个字典，每个字典都有一个唯一的名称。但是，如果你只是定义了一堆带有名称的字典，如何在不专门按名称访问每个字典的情况下遍历整个集合呢？答案是，将每个字典作为某个包含字典中的键值对，其中键是每个字典的唯一标识符（例如，每个产品的 UPC 或 SKU）。每个键的值将是该字典的所有键值对组成的字典。因此，语法如下：

```
containingdictionaryname = {
    key : {dictionary},
    key : {dictionary},
    key : {dictionary},
    ...
}
```

这只是字典的字典的语法。你需要按如下方式替换所有斜体占位符名称：

- `containingdictionaryname`: 这是分配给整个字典的名称。你可以使用任何喜欢的名称，但应该描述字典包含的内容。
- `key`: 每个键值必须是唯一的，例如产品的 UPC 或 SKU、用户的用户名，甚至只是某个序列号，只要不重复即可。
- `{dictionary}`: 将该字典项的所有键值对用花括号括起来，如果后面还有另一个字典，则在整个内容后跟一个逗号。

图 4-14 展示了一个示例，其中有一个名为 products（复数，因为它包含许多产品）的字典。这个字典又包含四个单独的产品。这些产品中的每一个都有一个唯一的键，例如 R80011、DWC09317 等等，这些可能是企业用于管理其自身库存的内部 SKU 编号。这四个产品中的每一个又都有 name、price 和 models 键。

![](img/dcee1ad8be3cf272156328b546ca6285_208_0.png)

复杂的语法，包含所有花括号、逗号和冒号，使得很难看清那里到底发生了什么（更不用说难以输入了）。但除了

