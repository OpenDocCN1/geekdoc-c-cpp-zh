

## 3.3 函数语句

JavaScript 的*函数语句*提供了一种声明变量并为其赋函数值的替代方式。下面的语句声明并初始化一个名为 `cubed` 的变量：

```javascript
function cubed(x) {
    return x * x * x;
}
```

我们更倾向于使用较长的形式，因为它清楚地表明函数是值。

## 3.4 函数作为函数的参数

所有程序员在某个时刻都会意识到，一遍又一遍地编写相同的代码是件坏事。如果你必须，比如说，加密一大批信用卡号码，你肯定不会为每个信用卡号码重复那 50 行左右的加密代码。相反，你会编写一个加密函数，将信用卡号码作为参数。³ 现在你的代码遵循 DRY（Don't Repeat Yourself，不要重复自己）原则——这是件好事。

有时代码重复更为隐蔽。考虑下面两个函数，它们都返回数组，这些数组是通过以特定方式处理输入数组的每个元素而生成的：

```javascript
var square_all = function(a) {
    var result = [];
    for (var i = 0; i < a.length; i++) {
        result[i] = a[i] * a[i];
    }
    return result;
};

var capitalize_all = function(a) {
    var result = [];
    for (var i = 0; i < a.length; i++) {
        result[i] = a[i].toUpperCase();
    }
    return result;
};
```

这两个函数*仅在一个小方面有所不同*。第一个函数对元素求平方；后者将其转换为大写。我们能否将公共结构编写一次，并通过这个小差异将其参数化？JavaScript 使这变得*非常*容易：

```javascript
var do_all = function(a, f) {
    var result = [];
    for (var i = 0; i < a.length; i++) {
        result[i] = f(a[i]);
    }
    return result;
};
```

你对每个数组元素执行的实际操作（例如，求平方、转换为大写）现在作为参数传递：

```javascript
var square_all = function(a) {
    return do_all(a, function(x) { return x * x; });
};

var capitalize_all = function(a) {
    return do_all(a, function(x) { return x.toUpperCase(); });
};
```

如果在整个 return 语句中间放置一个完整的函数值看起来晦涩难懂，你可以分别定义这些参数：

```javascript
var square = function(x) { return x * x; };
var capitalize = function(x) { return x.toUpperCase(); };
var square_all = function(a) { return do_all(a, square); };
var capitalize_all = function(a) { return do_all(a, capitalize); };
```

还记得上一章中调用 `a.sort()` 如何按字母顺序对数组 `a` 排序吗？如果需要，你可以向 `sort` 传递一个*比较函数*，使其以不同方式排序。比较函数是一个双参数函数，如果第一个参数小于第二个参数则返回负值，如果两个参数相等则返回 0，如果第一个参数较大则返回正值。

```javascript
var a = [3, 6, 10, 1, 40, 25, 8, 73];
a.sort(); // Alphabetically.
a.sort(function(x, y) { return x - y; }); // Numeric ascending.
a.sort(function(x, y) { return y - x; }); // Numeric descending.
```

我们刚刚展示了函数*可以*传递给其他函数，但我们还没有真正说明*为什么*这很重要。我们将在第 5 章中看到，传递函数是 JavaScript 处理网页中用户交互的方式。它恰好也是人工智能编程中最主流的编程范式之一。而且，正如 [Spo06] 中所述，它有助于构建超大规模的分布式应用程序。

3. 当这个概念对你来说变得习以为常时，你就已经超越了编程白带阶段。

## 3.5 从函数返回的函数

函数不仅可以传递给其他函数，还可以作为返回值返回。假设你需要一个将其参数加 10 的函数，还需要另一个加 17 的函数。我们可以将这些函数的相似部分集中在一处：

```javascript
var incrementer = function(n) {
    return function(x) { return x + n; }
}

var add_ten = incrementer(10);
var add_seventeen = incrementer(17);
alert(add_ten(236));                 // Alerts 246.
```

函数 `add_ten` 和 `add_seventeen`，以及调用 `incrementer` 返回的任何值，都称为*闭包*。闭包在一些非常复杂的 JavaScript 结构中起着不可或缺的作用，例如序列生成器和模块。这些主题远远超出了本书的范围，但详细信息可以在 [Fla06] 和 [Cro08a] 中找到。

## 本章小结

- 函数值是一个参数化的代码块，只要你愿意，就可以运行（或“调用”）任意多次。
- 调用函数时，我们将实参传递给它的形参。多余的参数会被初始化为 `undefined`。函数可以通过 `return` 语句将结果返回给调用者。
- JavaScript 函数是值，因此可以赋值给变量、作为参数传递给其他函数，以及从函数中返回。

## 练习

1. 编写一个函数，返回其两个参数的平均值。例如，调用 `average(-2, 10)` 应返回 4。
2. 编写一个函数，返回数组中所有项的平均值。例如，`average([4, 5, 7, 2])` 应返回 4.5。
3. 编写一个函数，返回给定字符在字符串中出现的次数。例如，给定字符串“Rat-a-tat-tat”和字符 t，你的函数应返回 5。
4. 详细解释此脚本会弹出什么内容：

```javascript
var x = 5;
var f = function() { alert(x); var x = 10; alert(x); };
f();
alert(x);
```

5. 详细解释运行此脚本时会发生什么：

```javascript
alert("Hello");
var alert = 2;
alert("World");
```

6. 编写一个名为 `twice` 的函数，它接受一个函数 `f` 和一个值 `x`，并返回 `f(f(x))`。
7. 定义一个名为 `toTheEighthPower` 的函数，它接受一个值 `x` 并返回 x^8。使用本章定义的 `square` 函数以及你在练习 6 中定义的 `twice` 函数。
8. 假设你尝试使用不正确的表达式 `doAll(a, square())` 来实现我们在第 3.4 节中编写的 `squareAll` 函数。解释为什么这是错误的。
9. 假设雇主、老师或朋友要求你编写一个函数，用于判断给定函数是否最终会结束，还是会永远运行下去。换句话说，你需要补全这个函数的函数体：

```javascript
// Returns true if the call f() finishes; false if it runs forever.
var finishes = function(f) {
    // Fill this in...
}
```

在尝试实现这个函数之前，请考虑以下函数：

```javascript
var paradox = function() {
    if (finishes(paradox)) {
        while (true) { }
    }
};
```

假设函数 `paradox` 会结束：第 2 行上的表达式 `finishes(paradox)` 将返回 true，但随后它会在第 3 行永远运行下去。现在假设它不会结束：第 2 行对 `finishes` 的调用将返回 false，此时它会到达函数体末尾并……结束。为什么这意味着从逻辑上、数学上、科学上来说，编写函数 `finishes` 是*不可能*的？

# 对象

**J**avaScript 值分为两种类型：*简单值*（数字、布尔值、字符串、null 和 undefined）和对象。本章展示如何定义和使用对象。

## 4.1 对象表示法

在 JavaScript 中，对象具有属性，属性具有值。属性值也可以是对象，从而可以定义复杂结构。*对象字面量*是定义新对象的表达式；下面给出几个示例。

```javascript
var dress =
    { size: 4, color: "green", brand: "DKNY", price: 834.95 };
var location = {
    latitude: 31.131013,
    longitude: 29.976977
};
var song = {
    title: "This Town",
    track_number: 6,
    album: "Beauty and the Beat",
    artist: "The Go-Go's",
    authors: ["Charlotte Caffey", "Jane Wiedlin"],
    duration: 200
};
```

