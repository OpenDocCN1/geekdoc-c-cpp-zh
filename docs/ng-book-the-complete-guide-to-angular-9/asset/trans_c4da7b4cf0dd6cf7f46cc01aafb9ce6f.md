

元素将拥有所有三个类：来自 class HTML 属性的 base，以及来自 [class] 赋值的 blue 和 round：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_174_0.png)

来自属性和指令的类

## NgFor

该指令的作用是重复给定的 DOM 元素（或一组 DOM 元素），并在每次迭代时传递数组中的一个元素。

语法是 *ngFor="let item of items"。

- let item 语法指定一个（模板）变量，用于接收 items 数组中的每个元素；
- items 是来自控制器的项集合。

为了说明，我们可以查看代码示例。我们在组件控制器上声明一个城市数组：

```
this.cities = ['Miami', 'Sao Paulo', 'New York'];
```

然后，在我们的模板中可以有以下 HTML 片段：

```
code/built-in-directives/src/app/ng-for-example/ng-for-example.component.html

<h4 class="ui horizontal divider header">
  Simple list of strings
</h4>

<div class="ui list" *ngFor="let c of cities">
  <div class="item">{{ c }}</div>
</div>
```

它将按预期在 div 中渲染每个城市：

简单的字符串列表

Miami

Sao Paulo

New York

### ngFor 指令用法的结果

我们也可以遍历像这样的对象数组：

```
code/built-in-directives/src/app/ng-for-example/ng-for-example.component.ts

this.people = [
  { name: "Anderson", age: 35, city: 'Sao Paulo' },
  { name: 'John', age: 12, city: 'Miami' },
  { name: 'Peter', age: 22, city: 'New York' }
];
```

然后根据每行数据渲染表格：

```
<h4 class="ui horizontal divider header">
    List of objects
</h4>
<table class="ui celled table">
    <thead>
        <tr>
            <th>Name</th>
            <th>Age</th>
            <th>City</th>
        </tr>
    </thead>
    <tbody>
        <tr *ngFor="let p of people">
            <td>{{ p.name }}</td>
            <td>{{ p.age }}</td>
            <td>{{ p.city }}</td>
        </tr>
    </tbody>
</table>
```

得到以下结果：

| 姓名 | 年龄 | 城市 |
| :--- | :--- | :--- |
| Anderson | 35 | Sao Paulo |
| John | 12 | Miami |
| Peter | 22 | New York |

### 渲染对象数组

我们也可以处理嵌套数组。如果我们想要按城市拆分的相同表格，可以轻松声明一个新的对象数组：

```
code/built-in-directives/src/app/ng-for-example/ng-for-example.component.ts

this.peopleByCity = [
    {
        city: 'Miami',
        people: [
            { name: 'John', age: 12 },
            { name: 'Angel', age: 22 }
        ],
    },
    {
        city: 'Sao Paulo',
        people: [
            { name: 'Anderson', age: 35 },
            { name: 'Felipe', age: 36 }
        ]
    }
];
```

然后我们可以使用 NgFor 为每个城市渲染一个 h2：

```
code/built-in-directives/src/app/ng-for-example/ng-for-example.component.html

<div *ngFor="let item of peopleByCity">
<h2 class="ui header">{{ item.city }}</h2>
```

并使用嵌套指令遍历给定城市的人员：

```
code/built-in-directives/src/app/ng-for-example/ng-for-example.component.html

<table class="ui celled table">
<thead>
<tr>
<th>Name</th>
<th>Age</th>
<th>City</th>
</tr>
</thead>
<tr *ngFor="let p of people">
<td>{{ p.name }}</td>
<td>{{ p.age }}</td>
<td>{{ p.city }}</td>
</tr>
</table>
```

生成以下模板代码：

```
code/built-in-directives/src/app/ng-for-example/ng-for-example.component.html

28 <h4 class="ui horizontal divider header">
29 Nested data
30 </h4>
31 
32 <div *ngFor="let item of peopleByCity">
33 <h2 class="ui header">{{ item.city }}</h2>
34 
35 <table class="ui celled table">
36 <thead>
37 <tr>
38 <th>Name</th>
<th>Age</th>
</tr>
</thead>
42 
43 <tr *ngFor="let p of item.people">
44 <td>{{ p.name }}</td>
45 <td>{{ p.age }}</td>
</tr>
47 </table>
48 </div>
```

它将为每个城市渲染一个表格：

### 嵌套数据

### 迈阿米

| 姓名 | 年龄 |
| --- | --- |
| John | 12 |
| Angel | 22 |

### 圣保罗

| 姓名 | 年龄 |
| --- | --- |
| Anderson | 35 |
| Felipe | 36 |

渲染嵌套数组

### 获取索引

在遍历数组时，有时我们需要每个项的索引。我们可以通过将语法 `let i = index` 追加到 `ngFor` 指令的值中来获取索引，两者由分号分隔。这样做时，ng2 会将当前索引分配给我们提供的变量（在此例中为变量 `i`）。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_179_0.png)

> 请注意，与 JavaScript 一样，索引始终从零开始。因此，第一个元素的索引为 0，第二个为 1，以此类推...

对我们的第一个示例做一些更改，添加如下的 `let num = index` 片段：

```
code/built-in-directives/src/app/ng-for-example/ng-for-example.component.html

53 <div class="ui list" *ngFor="let c of cities; let num = index">
54 <div class="item">{{ num + 1 }} - {{ c }}</div>
55 </div>
```

它将在城市名称前添加位置，如下所示：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_180_0.png)

## NgNonBindable

当我们想要告诉 Angular 不要编译或绑定页面的某个特定部分时，我们使用 ngNonBindable。

假设我们想在模板中渲染文本 {{ content }}。通常，该文本将绑定到 content 变量的值，因为我们使用 {{ }} 模板语法。

那么，我们如何渲染确切文本 {{ content }} 呢？我们使用 ngNonBindable 指令。

假设我们想要一个 div 来渲染该 content 变量的内容，并且紧接着我们想通过输出 "<- 这是 {{ content }} 渲染的内容" 来指出这一点，放在变量的实际值旁边。

为此，我们需要使用以下模板：

code/built-in-directives/src/app/ng-non-bindable-example/ng-non-bindable-example.component.html

```
1 <div class="ngNonBindableDemo">
2   <span class="bordered">{{ content }}</span>
3
4   <span class="pre" ngNonBindable>
5   &larr; This is what {{ content }} rendered
6   </span>
7 </div>
```

带有该 ngNonBindable 属性后，ng2 不会在第二个 span 的上下文中进行编译，从而保持其原样：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_181_0.png)

## 结论

Angular 只有少数几个核心指令，但我们可以组合这些简单的片段来创建动态、强大的应用。然而，所有这些指令都帮助我们输出动态数据，但不允许接受用户交互。

在下一章中，我们将学习如何让用户使用表单输入数据。

## Angular 中的表单

### 表单至关重要，表单很复杂

表单可能是 Web 应用程序最关键的方面。虽然我们通常从点击链接或移动鼠标中获得事件，但正是通过 *表单*，我们才能从用户那里获得大部分丰富的数据输入。

表面上看，表单似乎很简单：你创建一个 `input` 标签，用户填写它并点击提交。这有多难呢？

结果是，表单可能非常复杂。原因有以下几点：

- 表单输入旨在修改数据，无论是页面上还是服务器上
- 更改通常需要在页面上的其他位置反映
- 用户在输入内容方面有很大的自由度，因此您需要验证值
- UI 需要明确说明预期和错误（如果有）
- 依赖字段可能具有复杂的逻辑
- 我们希望能够测试表单，而不依赖 DOM 选择器

幸运的是，Angular 提供了工具来帮助解决所有这些问题。

- **表单控件**封装了表单中的输入，并为我们提供可操作的对象
- **验证器**让我们能够以任何想要的方式验证输入
- **观察者**让我们可以监视表单的变化并相应地响应

在本章中，我们将逐步介绍构建表单。我们将从一些简单的表单开始，逐步构建更复杂的逻辑。

