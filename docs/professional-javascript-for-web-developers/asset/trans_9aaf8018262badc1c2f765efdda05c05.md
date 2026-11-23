

第6章讨论了对象上属性的本质，以及如何手动设置每个属性的[[Configurable]]、[[Writable]]、[[Enumerable]]、[[Value]]、[[Get]]和[[Set]]特性来改变属性的行为。以类似的方式，ECMAScript 5添加了几种方法，允许你指定整个对象的行为。

需要牢记的一点是：一旦对象被设为防篡改，该操作将无法撤销。

## 不可扩展对象

默认情况下，JavaScript中的所有对象都是可扩展的，这意味着你可以随时向对象添加额外的属性和方法。例如，我可以定义一个对象，然后稍后决定向其添加另一个属性，如下所示：

```javascript
var person = { name: "Nicholas" };
person.age = 29;
```

尽管person对象在第一行已完全定义，但第二行仍能添加额外属性。Object.preventExtensions()方法会改变这种行为，使新属性和方法无法添加到对象中。例如：

```javascript
var person = { name: "Nicholas" };
Object.preventExtensions(person);
person.age = 29;
alert(person.age); //undefined
```

NonExtensibleObjectsExample01.htm

调用Object.preventExtensions()后，person对象将无法再添加新属性或方法。在非严格模式下，尝试添加新对象成员会被静默忽略，因此person.age的结果为undefined。在严格模式下，尝试添加不允许扩展的对象成员会抛出错误。

尽管对象无法添加新成员，但所有现有成员均不受影响。你仍然可以修改和删除已存在的成员。也可以使用Object.isExtensible()方法来确定对象是否可扩展：

![](img/aa3758c8bb399783ef1ddf650540c2c3_785_0.png)

```javascript
var person = { name: "Nicholas" };
alert(Object.isExtensible(person)); //true
Object.preventExtensions(person);
alert(Object.isExtensible(person)); //false
```

NonExtensibleObjectsExample02.htm

## 密封对象

ECMAScript 5中对象保护的下一级别是密封对象。密封对象不可扩展，且现有对象成员的[[Configurable]]特性被设置为false。这意味着属性和方法不能被删除，因为数据属性不能使用Object.defineProperty()更改为访问器属性，反之亦然。属性值仍然可以更改。

你可以使用`Object.seal()`方法来密封对象：

```javascript
var person = { name: "Nicholas" };
Object.seal(person);
person.age = 29;
alert(person.age); //undefined
delete person.name;
alert(person.name); //"Nicholas"
```

在此示例中，尝试添加age属性会被忽略。尝试删除name属性也会被忽略，因此值保持不变。这是非严格模式下的行为。在严格模式下，尝试添加或删除对象成员会抛出错误。

你可以使用`Object.isSealed()`来确定对象是否被密封。由于密封对象也不可扩展，密封对象对`Object.isExtensible()`也返回false：

```javascript
var person = { name: "Nicholas" };
alert(Object.isExtensible(person)); //true
alert(Object.isSealed(person)); //false

Object.seal(person);
alert(Object.isExtensible(person)); //false
alert(Object.isSealed(person)); //true
```

## 冻结对象

最严格的防篡改对象类型是*冻结对象*。冻结对象不可扩展且已被密封，并且数据属性的[[Writable]]特性被设置为false。访问器属性仍然可以写入，但前提是已定义[[Setter]]函数。ECMAScript 5定义了`Object.freeze()`来允许冻结对象：

```javascript
var person = { name: "Nicholas" };
Object.freeze(person);

person.age = 29;
alert(person.age); //undefined

delete person.name;
alert(person.name); //"Nicholas"

person.name = "Greg";
alert(person.name); //"Nicholas"
```

与防止扩展和密封一样，在非严格模式下，对冻结对象执行不允许的操作会被忽略，在严格模式下会抛出错误。

还有一个Object.isFrozen()方法用于检测冻结对象。由于冻结对象既被密封又不可扩展，它们对Object.isExtensible()返回false，对Object.isSealed()返回true：

```javascript
var person = { name: "Nicholas" };
alert(Object.isExtensible(person)); //true
alert(Object.isSealed(person)); //false
alert(Object.isFrozen(person)); //false

Object.freeze(person);

alert(Object.isExtensible(person)); //false
alert(Object.isSealed(person)); //true
alert(Object.isFrozen(person)); //true
```

*FrozenObjectsExample02.htm*

冻结对象对库作者尤其有用。JavaScript库中一个非常常见的问题是，人们意外（或故意）更改主库对象。冻结主库对象（或密封）可以帮助防止其中一些错误。

## 高级定时器

使用setTimeout()或setInterval()创建的定时器可用于实现有趣且有用的功能。尽管普遍存在JavaScript中的定时器实际上是线程的误解，但JavaScript运行在单线程环境中。因此，定时器只是将代码执行安排在未来的某个时间点。执行时机无法保证，因为其他代码可能在页面生命周期的不同时间控制JavaScript进程。页面下载时运行的代码、事件处理程序和Ajax回调都必须使用同一线程进行执行。浏览器的工作是确定在什么时间点哪些代码具有优先级。

将JavaScript视为在时间轴上运行会有所帮助。当页面加载时，首先执行的代码是使用<script>元素包含的任何代码。这通常只是函数和变量声明，以便在页面生命周期稍后使用，但有时也可能包含初始数据处理。在那之后，JavaScript进程等待更多代码执行。当进程不忙时，下一个要触发的代码会立即执行。例如，当按钮被单击时，onclick事件处理程序会立即执行，前提是JavaScript进程没有执行任何其他代码。此类页面的时间轴可能如图22-1所示。

![](img/aa3758c8bb399783ef1ddf650540c2c3_787_0.png)

在主JavaScript执行进程旁边，有一个代码队列，这些代码应在进程下次空闲时执行。随着页面经历其生命周期，代码按应执行的顺序添加到队列中。例如，当按钮被单击时，其事件处理程序代码会被添加到队列并在下一个可能时刻执行。当收到Ajax响应时，回调函数代码会被添加到队列。JavaScript中没有代码会立即执行；它会在进程空闲时尽快执行。

定时器通过在特定时间过去后插入代码来与此队列协作。请注意，将代码添加到队列并不意味着它会立即执行；它只是意味着它将在尽快时执行。将定时器设置为在150毫秒后执行，并不意味着代码将在150毫秒后执行；它意味着代码将在150毫秒后被添加到队列中。如果在该时间点队列中没有其他内容，定时器代码将被执行，从而营造出代码在指定时间精确执行的假象。在其他时候，代码可能需要显著更长的时间才能执行。

考虑以下代码：

```javascript
var btn = document.getElementById("my-btn");
btn.onclick = function(){
    setTimeout(function(){
        document.getElementById("message").style.visibility = "visible";
    }, 250);
    //other code
};
```

在此处，为按钮设置了一个事件处理程序。该事件处理程序设置一个定时器，以在250毫秒后调用。当按钮被单击时，onclick事件处理程序首先被添加到队列。当它执行时，定时器被设置，250毫秒后，指定的代码被添加到队列中以供执行。实际上，对setTimeout()的调用表示某些代码应稍后执行。

关于定时器最需要记住的一点是，指定的间隔表示定时器代码何时会被添加到队列，而不是代码何时实际执行。如果前面示例中的onclick事件处理程序花费了300毫秒来执行，那么定时器代码最早将在定时器设置后300毫秒执行。队列中的所有代码都必须等到JavaScript进程空闲后才能执行，无论它是如何被添加到队列中的（参见图22-2）。

![](img/aa3758c8bb399783ef1ddf650540c2c3_788_0.png)

## 图22-2

