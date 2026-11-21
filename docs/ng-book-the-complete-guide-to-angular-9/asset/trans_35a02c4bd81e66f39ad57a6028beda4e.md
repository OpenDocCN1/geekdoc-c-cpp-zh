

这个 Report 通过添加行，然后调用 run 来打印出这些行：

```
var r: Report = new Report(['First line', 'Second line']);
r.run();
```

运行这段代码应该显示：

```
First line
Second line
```

现在假设我们想要一个第二个报告，它接受一些标题和一些数据，但我们仍然想要复用 Report 类向用户展示数据的方式。

要复用 Report 类中的该行为，我们可以使用 extends 关键字进行继承：

```
class TabbedReport extends Report {
    headers: Array<string>;

    constructor(headers: string[], values: string[][]) {
        super(values);
        this.headers = headers;
    }

    run() {
        console.log(this.headers);
        super.run();
    }
}
```

```
var headers: string[] = ["Name"];
var data: string[][] = [['Alice Green', 'Paul Pfifer', 'Louis Blakenship']];
var r: TabbedReport = new TabbedReport(headers, data)
r.run();
```

## Utilities

ES6，以及由此扩展的 TypeScript 提供了许多让编程变得非常愉快的语法特性。其中两个重要的特性是：

- 箭头函数语法
- 模板字符串

## 箭头函数

Fat arrow => 函数是编写函数的简写表示法。

在 ES5 中，每当我们想要将函数作为参数使用时，都必须使用 function 关键字以及 {} 花括号，如下所示：

```
1 // ES5-like example
2 var data = ['Alice Green', 'Paul Pfifer', 'Louis Blakenship'];
3 data.forEach(function(line) { console.log(line); });
```

然而，使用 => 语法，我们可以将其重写如下：

```
1 // Typescript example
2 var data: string[] = ['Alice Green', 'Paul Pfifer', 'Louis Blakenship'];
3 data.forEach((line) => console.log(line));
```

当只有一个参数时，括号是可选的。=> 语法既可以用作表达式：

```
1 var evens = [2,4,6,8];
2 var odds = evens.map(v => v + 1);
```

也可以用作语句：

```
data.forEach( line => {
  console.log(line.toUpperCase())
});
```

=> 语法的一个重要特性是，它与周围代码共享相同的 this。这一点**很重要**，并且与你在 JavaScript 中正常创建函数时发生的情况不同。通常，当你在 JavaScript 中编写一个函数时，该函数会被赋予其自己的 this。有时在 JavaScript 中我们会看到这样的代码：

```
var nate = {
  name: "Nate",
  guitars: ["Gibson", "Martin", "Taylor"],
  printGuitars: function() {
    var self = this;
    this.guitars.forEach(function(g) {
      // this.name is undefined so we have to use self.name
      console.log(self.name + " plays a " + g);
    });
  }
};
```

因为箭头函数与其周围代码共享 this，我们可以改为这样写：

```
var nate = {
  name: "Nate",
  guitars: ["Gibson", "Martin", "Taylor"],
  printGuitars: function() {
    this.guitars.forEach( (g) => {
      console.log(this.name + " plays a " + g);
    });
  }
};
```

箭头函数是清理内联函数的好方法。它使在 JavaScript 中使用高阶函数变得更加容易。

## 模板字符串

在 ES6 中引入了新的模板字符串。模板字符串的两个绝佳特性是

- 1. 字符串中的变量（无需强制使用 + 进行连接）和
- 2. 多行字符串

### 字符串中的变量

此功能也称为“字符串插值”。其理念是你可以将变量直接放入字符串中。具体做法如下：

```
1 var firstName = "Nate";
2 var lastName = "Murray";
3
4 // interpolate a string
5 var greeting = `Hello ${firstName} ${lastName}`;
6
7 console.log(greeting);
```

请注意，要使用字符串插值，必须使用反引号将字符串括起来，而不是单引号或双引号。

### 多行字符串

反引号字符串的另一个绝佳特性是多行字符串：

```
var template = `
<div>
    <h1>Hello</h1>
    <p>This is a great website</p>
</div>
`
// do something with `template`
```

当我们想要在代码中放入一些稍长的字符串（例如模板）时，多行字符串非常有帮助。

## 总结

TypeScript/ES6 中还有许多其他特性，例如：

- 接口
- 泛型
- 导入和导出模块
- 装饰器
- 解构

我们将在本书中使用这些概念时逐一介绍，但目前这些基础知识应该足以让你入门。

让我们回到 Angular！

## Angular 的工作原理

在本章中，我们将讨论 Angular 的高级概念。我们将退后一步，以便看到所有部分是如何拼合在一起的。

> 如果你使用过 AngularJS 1.x，你会发现 Angular 具有用于构建应用程序的新思维模型。不要惊慌！作为 AngularJS 1.x 的用户，我们发现 Angular 既简单又熟悉。本书稍后我们将专门讨论如何将 AngularJS 1.x 应用转换为 Angular。

在接下来的章节中，我们不会深入探讨每个概念，而是将提供概述并解释基础理念。

第一个重大理念是，Angular 应用程序由组件组成。思考组件的一种方式是，它是教会浏览器新标签的方法。如果你有 Angular 1 背景，组件类似于 AngularJS 1.x 中的指令（事实证明，Angular 也有指令，但我们稍后会更多地讨论这一区别）。

然而，Angular 组件相对于 AngularJS 1.x 指令具有某些显著优势，我们将在下文讨论。首先，让我们从顶层开始：应用程序。

## 应用程序

Angular 应用程序只不过是一个组件树。

在该树的根部，顶层组件就是应用程序本身。当“启动”（又称引导）应用程序时，浏览器将渲染的就是它。

组件的一个优点是它们是可组合的。这意味着我们可以从较小的组件构建出较大的组件。应用程序只是一个渲染其他组件的组件。

由于组件以父/子树结构组织，当每个组件渲染时，它会递归渲染其子组件。

例如，让我们创建一个简单的库存管理应用程序，它由以下页面模型表示：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_121_0.png)

## 库存管理应用

考虑到这个模型，要编写此应用程序，我们首先要做的是将其拆分为组件。

在此示例中，我们可以将页面分为三个高级组件

- 1. 导航组件
- 2. 面包屑组件
- 3. 产品列表组件

## 导航组件

此组件将渲染导航部分。这将允许用户访问应用程序的其他区域。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_122_0.png)

导航组件

## 面包屑组件

这将渲染用户当前在应用程序中的位置的层次结构表示。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_122_1.png)

面包屑组件

## 产品列表组件

产品列表组件将是产品集合的表示。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_122_2.png)

产品列表组件

将此组件分解为下一级更小的组件，我们可以说产品列表由多个产品行组成。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_123_0.png)

## 产品行组件

当然，我们可以进一步细分，将每个产品行拆分为更小的部分：

- **产品图像** 组件负责渲染产品图像，给定其图像名称
- **产品部门** 组件将渲染部门树，例如 _男装 > 鞋类 > 运动鞋_
- **价格显示** 组件将渲染价格。想象一下，如果用户已登录，我们的实现会自定义价格以包含系统范围的分级折扣或包含运费等。我们可以将所有这些行为都实现到此组件中。

最后，将所有内容组合成树形表示，我们得到以下图表：

