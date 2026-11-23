

));
alert(person.name); // "Nicholas"
delete person.name;
alert(person.name); // "Nicholas"

这里，将 configurable 设置为 false 意味着该属性无法从对象中删除。在非严格模式下，对该属性调用 delete 没有任何效果，而在严格模式下会抛出错误。此外，一旦某个属性被定义为不可配置，它就不能再变回可配置。任何尝试调用 Object.defineProperty() 并更改 writable 以外的任何属性的操作都会导致错误：

```javascript
var person = {};
Object.defineProperty(person, "name", {
  configurable: false,
  value: "Nicholas"
});
//throws an error
Object.defineProperty(person, "name", {
  configurable: true,
  value: "Nicholas"
});
```

虽然你可以针对同一属性多次调用 Object.defineProperty()，但一旦 configurable 被设置为 false，就会存在限制。

使用 Object.defineProperty() 时，除非另有说明，否则 configurable、enumerable 和 writable 的值默认为 false。在大多数情况下，你可能不需要 Object.defineProperty() 提供的强大选项，但理解这些概念对于深入理解 JavaScript 对象非常重要。

> Internet Explorer 8 是首个实现 Object.defineProperty() 的版本。不幸的是，该实现非常有限。此方法只能用于 DOM 对象，并且只能创建访问器属性。由于其实现不完整，建议避免在 Internet Explorer 8 中使用 Object.defineProperty()。

## 访问器属性

访问器属性不包含数据值。相反，它们包含一个 getter 函数和一个 setter 函数的组合（虽然两者并非都必要）。当读取访问器属性时，会调用 getter 函数，该函数负责返回一个有效值；当写入访问器属性时，会调用一个带有新值的函数，该函数必须决定如何响应数据。访问器属性有四个特性：

- [[Configurable]] — 指示是否可以通过删除属性、更改属性特性或将属性更改为数据属性来重新定义该属性。默认情况下，直接在对象上定义的所有属性此值均为 true。
- [[Enumerable]] — 指示该属性是否会在 for-in 循环中返回。默认情况下，直接在对象上定义的所有属性此值均为 true。
- [[Get]] — 读取属性时调用的函数。默认值为 undefined。
- [[Set]] — 写入属性时调用的函数。默认值为 undefined。

无法显式定义访问器属性；必须使用 Object.defineProperty()。下面是一个简单示例：

![](img/aa3758c8bb399783ef1ddf650540c2c3_218_0.png)

```javascript
var book = {
    _year: 2004,
    edition: 1
};

Object.defineProperty(book, "year", {
    get: function(){
        return this._year;
    },

    set: function(newValue){
        if (newValue > 2004) {
            this._year = newValue - 2004;
            this.edition += newValue - 2004;
        }
    }
});

book.year = 2005;
alert(book.edition); // 2
```

在这段代码中，创建了一个名为 book 的对象，包含两个默认属性：_year 和 edition。_year 前的下划线是一种常见的表示法，用于指示该属性不打算从对象的方法外部访问。year 属性被定义为访问器属性，其中 getter 函数仅返回 _year 的值，而 setter 执行一些计算以确定正确的 edition。因此，将 year 属性更改为 2005 会导致 _year 和 edition 都变为 2。这是访问器属性的典型用例，即设置属性值会导致发生其他一些变化。

不必同时分配 getter 和 setter。仅分配 getter 意味着该属性不可写，尝试这样做将被忽略。在严格模式下，尝试写入仅具有 getter 的属性会抛出错误。同样，仅具有 setter 的属性不可读，在非严格模式下会返回值 `undefined`，而在严格模式下这样做会抛出错误。

在 ECMAScript 5 方法（适用于 Internet Explorer 9+、Firefox 4+、Safari 5+、Opera 12+ 和 Chrome；Internet Explorer 8 有部分实现）之前，使用两种非标准方法来创建访问器属性：`__defineGetter__()` 和 `__defineSetter__()`。这些方法最初由 Firefox 开发，后来被 Safari 3、Chrome 1 和 Opera 9.5 复制。可以使用这些旧方法将前面的示例重写如下：

```javascript
var book = {
    _year: 2004,
    edition: 1
};

// legacy accessor support
book.__defineGetter__("year", function() {
    return this._year;
});

book.__defineSetter__("year", function(newValue) {
    if (newValue > 2004) {
        this._year = newValue;
        this.edition += newValue - 2004;
    }
});

book.year = 2005;
alert(book.edition); // 2
```

在不支持 `Object.defineProperty()` 的浏览器中，无法修改 [[Configurable]] 或 [[Enumerable]]。

### 定义多个属性

由于在对象上定义多个属性的可能性很高，ECMAScript 5 提供了 `Object.defineProperties()` 方法。该方法允许你一次使用描述符定义多个属性。它有两个参数：要添加或修改属性的对象，以及一个对象，其属性名对应要添加或修改的属性名。例如：

```javascript
var book = {};

Object.defineProperties(book, {
    _year: {
        value: 2004
    },

    edition: {
        value: 1
    },
    year: {
        get: function(){
            return this.__year;
        },
        set: function(newValue){
            if (newValue > 2004) {
                this.__year = newValue;
                this.edition += newValue - 2004;
            }
        }
    });
```

MultiplePropertiesExample01.htm

这段代码在 `book` 对象上定义了两个数据属性 `__year` 和 `edition`，以及一个名为 `year` 的访问器属性。生成的对象与前一节中的示例相同。唯一的区别是所有这些属性都是同时创建的。

`Object.defineProperties()` 方法在 Internet Explorer 9+、Firefox 4+、Safari 5+、Opera 12+ 和 Chrome 中受支持。

### 读取属性特性

也可以使用 ECMAScript 5 的 `Object.getOwnPropertyDescriptor()` 方法检索给定属性的属性描述符。该方法接受两个参数：属性所在的对象和要检索其描述符的属性名。返回值是一个对象，对于访问器属性包含 `configurable`、`enumerable`、`get` 和 `set` 属性；对于数据属性包含 `configurable`、`enumerable`、`writable` 和 `value` 属性。示例：

![](img/aa3758c8bb399783ef1ddf650540c2c3_220_0.png)

```javascript
var book = {};
Object.defineProperties(book, {
    __year: {
        value: 2004
    },
    edition: {
        value: 1
    },
    year: {
        get: function(){
            return this.__year;
        },
        set: function(newValue){
            if (newValue > 2004) {
                this.__year = newValue;
                this.edition += newValue - 2004;
            }
        }
    }
});

var descriptor = Object.getOwnPropertyDescriptor(book, "_year");
alert(descriptor.value); //2004
alert(descriptor.configurable); //false
alert(typeof descriptor.get); //"undefined"

var descriptor = Object.getOwnPropertyDescriptor(book, "year");
alert(descriptor.value); //undefined
alert(descriptor.enumerable); //false
alert(typeof descriptor.get); //"function"
```

对于数据属性 _year，value 等于原始值，configurable 为 false，get 为 undefined。对于访问器属性 year，value 为 undefined，enumerable 为 false，get 是指向指定 getter 函数的指针。

`Object.getOwnPropertyDescriptor()` 方法可以用于 JavaScript 中的任何对象，包括 DOM 和 BOM 对象。该方法在 Internet Explorer 9+、Firefox 4+、Safari 5+、Opera 12+ 和 Chrome 中受支持。

## 对象创建

虽然使用 Object 构造函数或对象字面量是创建单个对象的便捷方式，但有一个明显的缺点：创建具有相同接口的多个对象需要大量代码重复。为了解决这个问题，开发人员开始使用工厂模式的变体。

### 工厂模式

工厂模式是软件工程中一种广为人知的设计模式，用于抽象创建特定对象的过程。（其他设计模式及其在 JavaScript 中的实现将在本书后面讨论。）由于 ECMAScript 中无法定义类，开发人员创建了函数来封装具有特定接口的对象的创建，如本示例所示：

```javascript
function createPerson(name, age, job){
    var o = new Object();
    o.name = name;
    o.age = age;
    o.job = job;
    o.sayName = function(){
        alert(this.name);
    };
    return o;
}
```

