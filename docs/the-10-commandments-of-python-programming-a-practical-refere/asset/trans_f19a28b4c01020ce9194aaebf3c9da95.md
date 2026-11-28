
| 操作符（语法） | 基本含义 | Python 中的示例表达式 |
| :--- | :--- | :--- |
| repr()<br>repr(obj) | 返回一个包含对象可打印表示形式的字符串。 | >>> name = "John"<br>>> print(repr(name))<br># OUTPUT:<br>'John' |
| reversed()<br>reversed(sequence_object)<br>sequence_object - 一个可迭代对象（tuple、string、list、range 等） | 返回一个反向迭代器。 | >>> seq_name = 'Michael'<br># reverse of a name<br>>> print(list(reversed(seq_name)))<br>>> seq_name == range(5, 9)<br>>> seq_range = range(9, 5, -1)<br>>> print(list(reversed(seq_range)))<br># OUTPUT:<br>['e', 'l', 'a', 'c', 'i', 'h', 'M']<br>['k', '7', '6', '5'] |
| round()<br>round(number[, ndigits])<br>number - 要舍入的数字 | 返回数字四舍五入到小数点后 ndigits 位精度。<br>如果省略 ndigits 或为 None，函数默认为 0。 | >>> number = 19.28<br>>> rounded_number = round(number)<br># round(19.28) to the nearest integer<br># print(rounded_number)<br># OUTPUT:<br>19 |
| set()<br>set(iterable) | 返回一个新的 set 对象。 | >>> print(set('Python'))<br># OUTPUT:<br>{'e', 'r', 'w', 'y', 't', 'o', 'p'} |
| slice()<br>slice(stop)<br>slice(start, stop[, step])<br>start (optional) - 对象切片开始的起始整数。如果未提供，默认为 None。<br>stop - 对象切片结束的整数。<br>step (optional) - 决定每个索引之间切片增量的整数值。如果未提供，默认为 None。 | 返回一个表示一组索引的切片对象。 | >>> text = 'Michael_Jackson'<br># get slice object to slice Michael<br>>> sliced_text = slice(7)<br>>> print(text[sliced_text])<br># OUTPUT:<br>Michael |
| sorted()<br>sorted(iterable, key=None, reverse=False) | 从 iterable 的项目中返回一个新的已排序列表。 | >>> values = [4, 2, 12, 5, 7, 1]<br>>> sorted_values = sorted(values)<br>>> print(sorted_values)<br># OUTPUT:<br>[1, 2, 4, 5, 7, 12] |
| reversed() | 返回一个按逆序访问给定序列的迭代器。 | |
| key (可选) - 用作排序比较键的函数。默认为 None。 | | |
| staticmethod()<br>staticmethod(function) | 将方法转换为静态方法。 | >>> class Multiply:<br>>> def multiplyNumbers(x, y):<br>>> return x * y<br>>> Multiply.multiplyNumbers = staticmethod(Multiply.multiplyNumbers)<br>>> print( |
| super() | 返回一个代理对象，允许你访问基类的方法。 | >>> class animal(object):<br>>> def __init__(self, animalName):<br>>> print(animalName, 'is a domesticated animal.')<br>>> class horse(animal):<br>>> def __init__(self):<br>>> print('horse has strong legs.')<br>>> super().__init__('horse')<br><br># OUTPUT:<br>horse has strong legs.<br>horse is a domesticated animal. |
| tuple() | 与其说是一个函数，不如说是一个序列类型 | >>> creating tuple from a list<br>>> tup1 = tuple([5, 4, 3])<br>>> print(tup1, tup2)<br><br># creating a tuple from a string<br>>> tup1 = tuple('Michael')<br>>> print(tup1, tup2) |
| type() | 返回对象的类型。 | >>> alpha_list = ['a', 'b', 'c']<br>>> type(alpha_list)<br>>> alphanumeric_dict = {'A': 'one', 'B': 'two'}<br>>> type(alphanumeric_dict)<br># OUTPUT:<br><class 'list'><br><class 'dict'> |
| vars() | | >>> class players:<br>>> def __init__(self, Jordan=1, Kareem=2):<br>>> self.Jordan = Jordan<br>>> self.Kareem = Kareem<br>>> NBAplayers = players()<br>>> # returns __dict__ of the NBAplayers object<br>>> print(vars(NBAplayers))<br># OUTPUT:<br>{'Jordan': 1, 'Kareem': 2} |
| object() | 返回给定对象的 ... 对象实例，或 ... 属性。 | |
| zip() | 接受可迭代对象（可以是零个或多个），将它们聚合为元组并返回。 | >>> people = ['John', 'Lisa', 'Mark']<br>>> heights = [4.5, 3.8, 5.6]<br>>> result = zip(people, heights)<br>>> print(result)<br>>> print(list(result))<br># OUTPUT:<br>[('John', 4.5), ('Lisa', 3.8), ('Mark', 5.6)] |
