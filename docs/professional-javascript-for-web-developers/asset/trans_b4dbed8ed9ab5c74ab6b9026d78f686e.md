

这个问题在流行的 Prototype JavaScript 库中出现过，该库在 `document` 对象上实现了 `getElementsByClassName()` 方法，返回的是一个 `Array` 实例，并且还被扩展了一个名为 `each()` 的方法。John Resig 在他的博客中概述了导致该问题的一系列事件。在他的文章（http://ejohn.org/blog/getelementsbyclassname-pre-prototype-16/）中，他指出问题出在浏览器开始原生实现 `getElementsByClassName()` 时，该方法返回的不是 `Array`，而是一个没有 `each()` 方法的 `NodeList`。使用 Prototype 库的开发者已经习惯于编写如下代码：

```
document.getElementsByClassName('selected').each(Element.hide);
```

虽然这段代码在未原生实现 `getElementsByClassName()` 的浏览器中运行良好，但在原生实现了该方法的浏览器中会导致错误，原因是返回值存在差异。你无法预测浏览器厂商未来会如何修改原生对象，因此以任何方式修改它们都可能导致问题，因为当你的实现与他们的实现发生冲突时，问题就会浮出水面。

因此，最佳方法是永远不要修改你不拥有的对象。只有当你自己创建对象时（例如自定义类型或对象字面量），你才拥有该对象。你不拥有 `Array`、`document` 等对象，因为它们在你的代码执行之前就已经存在。你仍然可以通过以下方式为对象创建新功能：

- 创建一个具有所需功能的新对象，并让它与感兴趣的对象进行交互。
- 创建一个继承自你想要修改的类型的自定义类型。然后你可以为自定义类型添加额外功能。

许多 JavaScript 库现在都遵循这种开发理论，使它们能够在浏览器不断变化的同时成长和适应。

## 避免全局变量

尊重对象所有权与尽可能避免全局变量和函数密切相关。再次强调，这与为脚本执行创建一致且易于维护的环境有关。最多应创建一个全局变量，其他对象和函数都挂载在其上。请参考以下示例：

```
//two globals - AVOID!!!
var name = "Nicholas";
function sayName() {
    alert(name);
}
```

这段代码包含两个全局变量：变量 `name` 和函数 `sayName()`。可以将它们轻松地创建在一个包含两者的对象上，如下例所示：

```
//one global - preferred
var MyApplication = {
    name: "Nicholas",
    sayName: function() {
        alert(this.name);
    }
};
```

这段重写后的代码引入了一个单一的全局对象 MyApplication，name 和 sayName() 都挂载在其上。这样做解决了之前代码中存在的几个问题。首先，变量 name 会覆盖 window.name 属性，可能会干扰其他功能。其次，它有助于澄清功能所在的位置。调用 MyApplication.sayName() 是一个合乎逻辑的提示，表明代码中的任何问题都可以通过查看定义 MyApplication 的代码来识别。

单一全局方法的扩展是命名空间的概念，该概念由 Yahoo! User Interface (YUI) 库推广。命名空间涉及创建一个对象来保存功能。在 YUI 的 2.x 版本中，有几个命名空间用于挂载功能。以下是一些示例：

- YAHOO.util.Dom — 用于操作 DOM 的方法。
- YAHOO.util.Event — 用于与事件交互的方法。
- YAHOO.lang — 用于帮助处理低级语言特性的方法。

对于 YUI，单一全局对象 YAHOO 充当容器，其他对象定义在其上。只要对象仅用于以这种方式将功能分组在一起，它们就被称为命名空间。整个 YUI 库都建立在这个概念之上，使其能够与同一页面上的任何其他 JavaScript 库共存。

命名空间的关键在于决定一个大家都同意使用且足够独特的全局对象名称，以便其他人不太可能也使用它。在大多数情况下，这可以是你正在为其开发代码的公司名称，例如 YAHOO 或 Wrox。然后你可以开始创建命名空间来分组你的功能，如下例所示：

```javascript
//create global object
var Wrox = {};

//create namespace for Professional JavaScript
Wrox.ProJS = {};

//attach other objects used in the book
Wrox.ProJS.EventUtil = ( ... );
Wrox.ProJS.CookieUtil = { ... };
```

在此示例中，Wrox 是创建命名空间的全局对象。如果本书的所有代码都放在 Wrox.ProJS 命名空间下，其他作者也可以将他们的代码添加到 Wrox 对象上。只要每个人都遵循此模式，就不必担心其他人也会编写名为 EventUtil 或 CookieUtil 的对象，因为它们将存在于不同的命名空间中。请参考此示例：

```javascript
//create namespace for Professional Ajax
Wrox.ProAjax = {};

//attach other objects used in the book
Wrox.ProAjax.EventUtil = { ... };
Wrox.ProAjax.CookieUtil = { ... };
```

```
//you can still access the ProJS one
Wrox.ProJS.EventUtil.addHandler( ... );

//and the ProAjax one separately
Wrox.ProAjax.EventUtil.addHandler( ... );
```

虽然命名空间需要多写一点代码，但为了可维护性，这种权衡是值得的。命名空间有助于确保你的代码可以与页面上的其他代码以无害的方式协同工作。

## 避免 null 比较

由于 JavaScript 不会执行任何自动类型检查，因此这成为开发者的责任。结果是，JavaScript 代码中实际进行的类型检查非常少。最常见的类型检查是查看一个值是否为 null。不幸的是，将值与 null 进行比较被过度使用，并且经常由于类型检查不足而导致错误。请参考以下示例：

```
function sortArray(values){
    if (values != null)        //AVOID!!
        values.sort(comparator);
    }
}
```

此函数的目的是使用给定的比较器对数组进行排序。values 参数必须是数组，函数才能正确执行，但 if 语句仅检查 values 不是 null。有几个值可以通过 if 语句，包括任何字符串或任何数字，这将导致函数抛出错误。

实际上，null 比较很少足够好以供使用。值应该根据其预期类型进行检查，而不是根据其非预期类型进行检查。例如，在之前的代码中，values 参数预期是一个数组，因此你应该检查它是否是数组，而不是检查它是否不是 null。该函数可以更恰当地重写如下：

```
function sortArray(values){
    if (values instanceof Array) {   //preferred
        values.sort(comparator);
    }
}
```

此版本的函数可以防止所有无效值，并且根本不需要使用 null。

> 这种识别数组的技术在多帧网页中无法正常工作，因为每个帧都有自己的全局对象，因此也有自己的 Array 构造函数。如果你在帧之间传递数组，可能需要改为测试 sort() 方法是否存在。

如果在代码中看到 null 比较，请尝试使用以下技术之一将其替换：

- 如果值应该是引用类型，请使用 `instanceof` 运算符检查其构造函数。
- 如果值应该是原始类型，请使用 `typeof` 运算符检查其类型。
- 如果你期望一个具有特定方法名的对象，请使用 `typeof` 运算符确保给定名称的方法存在于对象上。

代码中的 `null` 比较越少，就越容易确定代码的目的并消除不必要的错误。

## 使用常量

尽管 JavaScript 没有正式的常量概念，但它们仍然很有用。其理念是将数据与应用程序逻辑隔离，以便在不引入错误的风险下更改数据。请参考以下示例：

```
function validate(value){
 if (!value){
 alert("Invalid value!");
 location.href = "/errors/invalid.php";
 }
 }
```

此函数中包含两个数据：显示给用户的消息和 URL。在用户界面中显示的字符串应始终以支持国际化的方式提取。URL 也应提取，因为它们随着应用程序的增长往往会发生变化。基本上，这些数据中的每一个都有可能因各种原因而更改，而更改意味着需要进入函数并在那里修改代码。每当你修改应用程序逻辑代码时，就可能引入错误。你可以通过将数据提取为单独定义的常量，将应用程序逻辑与数据变化隔离开来。请参考以下示例：

```
var Constants = {
 INVALID_VALUE_MSG: "Invalid value!",
 INVALID_VALUE_URL: "/errors/invalid.php"
};
```

```
function validate(value){
 if (!value){
 alert(Constants.INVALID_VALUE_MSG);
 location.href = Constants.INVALID_VALUE_URL;
 }
 }
```

在这段重写后的代码中，消息和 URL 都已定义在 `Constants` 对象上；函数随后引用这些值。这种设置允许数据更改，而你永远不需要触及使用它的函数。`Constants` 对象甚至可以定义在完全独立的文件中，并且该文件可以由某个进程生成，该进程根据国际化设置包含正确的值。

