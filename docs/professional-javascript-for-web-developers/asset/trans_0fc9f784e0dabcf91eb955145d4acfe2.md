

- get — 定义在读取属性时调用的函数。该函数接收两个参数：正在读取的对象引用和属性名。对象引用可以是代理本身，也可以是继承自代理的对象。

- set — 定义在写入属性时调用的函数。该函数接收三个参数：正在写入的对象引用、属性名和属性值。与 get 类似，对象引用可以是代理本身，也可以是继承自代理的对象。

- enumerate — 定义在将代理置于 for-in 循环中时调用的函数。该函数必须返回一个字符串数组，包含用于 for-in 循环的适当属性名。

- keys — 定义在对代理调用 Object.keys() 时调用的函数。与 enumerate 类似，该函数必须返回一个字符串数组。

代理主要用于在需要暴露 API 的同时，防止某些底层数据被直接操纵。例如，假设你想实现一个传统的栈数据类型。尽管数组可以充当栈，但你希望确保人们只能使用 push()、pop() 和 length。在这种情况下，你可以创建一个作用于数组但仅暴露这三个对象成员的代理：

```
/* Another ES6 Proxy experiment. This one creates a stack whose underlying
 * Implementation is an array. The proxy is used to filter out everything
 * but "push", "pop", and "length" from the interface, making it a pure
 * stack where you can't manipulate the contents.
 */
var Stack = function(){

	var stack = [],
		allowed = [ "push", "pop", "length" ];

	return Proxy.create({
		get: function(receiver, name){
			if(allowed.indexOf( name ) > -1){
				if(typeof stack[name] == "function"){
					return stack[name].bind(stack);
				} else {
					return stack[name];
				}
			} else {
				return undefined;
			}
		}
	});
};

var mystack = new Stack();
mystack.push("hi");
mystack.push('goodbye');
console.log(mystack.length); //1
console.log(mystack[0]); //undefined
console.log(mystack.pop()); //'goodbye'
```

这段代码创建了一个名为 Stack 的构造函数。Stack 构造函数不作用于 `this`，而是返回一个作用于数组的对象。get 陷阱是唯一定义的陷阱，它在返回值之前只需检查允许的属性数组即可。所有不允许的属性在被引用时最终都会返回 undefined，而 push()、pop() 和 length 则按预期工作。这段代码的关键在于 get 陷阱的声明，它根据允许的成员过滤对象成员的获取。如果成员是一个函数，则返回该函数的绑定版本，以便它作用于底层数组对象，而不是代理对象本身。

## 代理函数

除了创建代理对象，你还可以在 Harmony 中创建代理函数。代理函数与代理对象相同，只是它是可执行的。代理函数通过使用 Proxy.createFunction() 方法并传入处理程序对象、调用陷阱函数和可选的构造函数陷阱函数来创建。例如：

```
var proxy = Proxy.createFunction(handler, function() {}, function() {});
```

处理程序对象拥有与代理对象相同的可用陷阱。调用陷阱函数是在执行代理函数时要执行的代码，例如 proxy()。构造函数陷阱是在使用 new 运算符调用代理函数时要执行的代码，例如 new proxy()。如果未定义构造函数陷阱，则调用陷阱也用作构造函数陷阱。

## Map 和 Set

Map 类型（也称为简单映射）的唯一目的是存储键值对列表。开发人员通常为此使用通用对象，但这会带来代价，因为键很容易与原生属性混淆。简单映射将键和值与对象的属性分开，以便更安全地存储此信息。示例用法如下：

```
var map = new Map();
map.set("name", "Nicholas");
map.set("book", "Professional JavaScript");
console.log(map.has("name")); //true
console.log(map.get("name")); //"Nicholas"
map.delete("name");
```

简单映射的基本 API 由 get()、set()、has() 和 delete() 组成，每个方法都按其名称所示执行操作。键可以是原始值或引用值。

与简单映射相关的是 `Set` 类型。集合只是一组没有重复项的项目。与简单映射不同，集合只有键，没有关联的值。基本 API 包含用于添加项目的 `add()`、用于检查项目是否存在的 `has()` 和用于删除项目的 `delete()`。示例用法如下：

```
var set = new Set();
set.add("name");
console.log(set.has("name")); //true
set.delete("name");
console.log(set.has("name")); //false
```

截至 2011 年 10 月，`Map` 和 `Set` 的规范尚不完整，因此在 JavaScript 引擎开始实现它们之前，此处的详细信息可能会更改。

## WeakMap

`WeakMap` 类型很有趣，因为它是第一个允许你知道对象何时被完全取消引用的 ECMAScript 特性。`WeakMap` 的工作方式与简单映射类似，用于存储键值对。`WeakMap` 的重大区别在于键必须是对象，并且当对象不再存在时，关联的键值对会从 `WeakMap` 中删除。例如：

```
var key = {};
map = new WeakMap();
map.set(key, "Hello!");
//dereference the key so the value is also removed
key = null;
```

`WeakMap` 的用例目前尚不明确，但这种结构在 Java 中也以 `WeakHashMap` 的形式出现，因此这为 JavaScript 带来了另一种数据结构选项。

## StructType

JavaScript 公认的缺点之一是使用单一数据类型来表示所有数字。WebGL 引入了类型化数组来帮助解决这个问题，ECMAScript 6 引入了类型化结构，以进一步将更多数值数据类型集成到语言中。`struct` 类型类似于 C 语言中的结构体，你可以将多个属性组合成单个记录。JavaScript 中的结构体类型允许你通过指定属性及其包含的数据类型来创建类似的数据结构。初始实现定义了几个块类型：

- uint8 — 无符号 8 位整数
- int8 — 有符号 8 位整数
- uint16 — 无符号 16 位整数
- int16 — 有符号 16 位整数
- uint32 — 无符号 32 位整数
- int32 — 有符号 32 位整数
- float32 — 32 位浮点数
- float64 — 64 位浮点数

块类型包含单个值，未来预计会添加超过这最初八个的更多类型。

结构体类型是通过使用对象字面量形式的属性定义来实例化 StructType 而创建的。例如：

```
var Size = new StructType({ width: uint32, height: uint32 });
```

这段代码创建了一个名为 Size 的新结构体类型，包含两个属性：width 和 height。每个属性都保存一个无符号 32 位整数。变量 Size 实际上是一个构造函数，可以像对象构造函数一样使用。你可以通过将包含属性值的对象字面量传递给构造函数来初始化结构体类型的实例：

```
var boxSize = new Size({ width: 80, height: 60 });
console.log(boxSize.width); //80
console.log(boxSize.height); //60
```

在这里，创建了一个宽度为 80、高度为 60 的 Size 新实例。这些属性可以读写，但始终必须包含 32 位无符号整数。

可以通过将每个属性定义为另一个结构体类型来创建更复杂的结构体类型。例如：

```
var Location = new StructType({ x: int32, y: int32 });
var Box = new StructType({ size: Size, location: Location });
var boxInfo = new Box({ size: { width: 80, height: 60 }, location: { x: 0, y: 0 } });
console.log(boxInfo.size.width); //80
```

此示例创建了一个名为 Location 的简单结构体类型和一个名为 Box 的复杂结构体类型，其属性定义为结构体类型。Box 构造函数仍然接受定义每个属性值的对象字面量，并会进行类型检查以确保值为正确的数据类型。

## ArrayType

与结构体类型密切相关的是数组类型。数组类型允许创建值限制为特定类型的数组，这与 WebGL 类型化数组非常相似。要创建新数组类型，请调用 ArrayType 构造函数并传入它应保存的数据类型以及数组中将包含的项目数。例如：

```
var SizeArray = new ArrayType(Size, 2);
var boxes = new SizeArray([ { width: 80, height: 60 }, { width: 50, height: 50 } ]);
```

