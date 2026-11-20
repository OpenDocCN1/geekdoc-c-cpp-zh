

而不是方法，正如我们在上一节中所见。所以，与其继承整个 Gorilla 类，不如从 Gorilla 类中借用 banana 方法！

```
banana = Gorilla.prototype.banana;
```

更好的方法是将 banana() 方法移动到一个单独的对象中，然后将其作为 mixin 添加到 Gorilla 类以及任何其他需要它的对象中。

作者（也是全能的 JavaScript 天才）Eric Elliot 关于这一点⁴ 有很多值得一读的内容。

## Quiz Ninja 项目

在本章中，我们将对测验游戏的用户界面进行重大更改。我们将不再使用文本输入来回答问题，而是提供三个选项，玩家可以通过单击答案来选择。这涉及到目前为止对代码所做的最大更改，所以让我们开始吧。

我们要做的第一件事是更新 index.html 文件，用一个空的 <div> 元素替换表单。它仍然会有一个 ID 为 response，因为我们将把包含玩家可点击答案的按钮放在这里：

```
<div id='response'></div>
```

然后我们需要从 view 对象中删除表单辅助方法。可以删除 view.resetForm() 方法，以及在 view.setup() 方法中对它的调用。需要删除以下代码：

```
resetForm(){
    this.response.answer.value = '';
    this.response.answer.focus();
}
```

```
// ... inside setup()
this.resetForm();
```

我们还可以从 main.js 的末尾删除这一行，因为我们不再需要在游戏开始时隐藏表单：

```
view.hide(view.response);
```

接下来我们需要将 ask() 函数更新为如下内容：

```
ask(name){
console.log('ask() invoked');
if(this.questions.length > 2) {
shuffle(this.questions);
this.question = this.questions.pop();
const options = [this.questions[0].realName,
this.questions[1].realName, this.question.realName];
shuffle(options);
const question = 'What is ${this.question.name}'s real name}';
view.render(view.question,question);
view.render(view.response,view.buttons(options));
} else {
this.gameOver();
}
}
```

首先，这需要检查 quiz.questions.length 属性是否大于 2，而不是 0，因为我们需要在问题数组中至少有三个可能的选项，才能提出问题并呈现三个可能的答案。然后我们像以前一样打乱问题数组并选择一个问题。

下一部分涉及选择我们将呈现给玩家的三个选项。这些选项被放置在一个名为 options 的数组中。显然，其中一个选项必须是正确答案，即 this.question.realName。其他两个选项只是打乱数组中的第一个和第二个元素。由于我们打乱数组是为了随机选择一个问题，这意味着每次选择选项时，前两个元素也会不同。现在需要显示这些选项，因此我们需要使用 view.render() 方法，尽管我们需要使用名为 view.buttons() 的辅助方法来创建要呈现的 HTML。将以下代码添加到 view 对象中：

```
buttons(array){
 return array.map(value =>
 `<button>${value}</button>` ).join('');
 }
```

该方法接受一个数组作为参数，然后使用 map() 方法将数组中的每个值用 HTML <button> 标签包围。然后它将数组的每个元素连接起来，生成一个 HTML 字符串。例如，如果将数组 [ 'Clark Kent' , 'Bruce Wayne' , 'Diana Prince' ] 作为参数传递给该函数，它将返回以下 HTML 字符串：

```
<button>Clark Kent</button> <button>Bruce Wayne</button> <button>Diana Prince</button>
```

然后可以将其作为 view.render() 方法的参数，用于在 response <div> 中显示按钮列表。

当玩家单击其中一个按钮时，答案将被提交。这意味着我们需要将事件监听器更改为在 click 事件上触发，而不是 submit 事件。将 main.js 底部的代码更改为以下内容：

```
view.response.addEventListener('click', (event) => game.check(event, false));
```

它仍然会调用 game.check() 方法，但仅当玩家单击 "response" <div> 内的按钮时才会调用。

我们还需要更新 game.check() 方法，以考虑到玩家的响应来自单击按钮而不是提交表单。更新函数定义，使其如下所示：

```
check(event){
    console.log('check(event) invoked');
    const response = event.target.textContent;
    const answer = this.question.realName;
    if(response == answer){
        view.render(view.result,'Correct!',{'class':'correct'});
        this.score++;
    }
    view.render(view.score,this.score);
    view.render(view.result,'Wrong! The correct answer was ${answer}','{'class':'wrong'});
    this.ask();
}
```

我们已删除 event.preventDefault() 行，因为不再需要它，因为我们不使用表单来提交答案。我们还需要在方法末尾删除对 view.resetForm() 的调用。由于我们不使用表单，因此不需要重置它。response 变量需要更新以指向按钮元素内包含的文本，该文本存储在 event.target.textContent 中。然后我们可以使用它来将玩家的响应与实际答案进行比较。

最后，我们可能应该更新包含问题的 quiz 对象，使其包含更多问题，因为只有三个问题时，游戏结束前只能进行一轮：

```
const quiz = [
    { name: "Superman",realName: "Clark Kent" },
    { name: "Wonder Woman",realName: "Diana Prince" },
    { name: "Batman",realName: "Bruce Wayne" },
    { name: "The Hulk",realName: "Bruce Banner" },
    { name: "Spider-man",realName: "Peter Parker" },
    { name: "Cyclops",realName: "Scott Summers" }
];
```

你可以添加一些额外的问题，拥有超过三个选项会让游戏更有趣！

尝试在浏览器中打开 index.html 来玩这个测验。提供玩家可以选择的选项，无需输入即可让游戏更容易玩：

![](img/e25e4472c1fc278a7ec6b680e8bc627d_524_0.png)

12-3. 测验中的多选选项

你可以在 CodePen⁵ 上查看实时示例。

## 章节总结

- 面向对象编程（OOP）是一种使用封装自身属性和方法的对象进行编程的方式。
- OOP 的主要概念是封装、多态和继承。
- 构造函数可用于创建对象实例。
- ES6 引入了使用 `class` 关键字的类声明。这些可以用来替代构造函数。
- 在构造函数或类声明中，关键字 `this` 指的是函数返回的对象。
- 类或构造函数的所有实例都继承其原型的所有属性和方法。
- 原型是动态的，因此可以向现有实例添加新属性和方法。
- 原型链用于查找可用方法。如果对象缺少某个方法，JavaScript 将检查其原型是否有该方法。如果没有，它将检查该函数的原型，直到找到该方法或到达 `Object` 构造函数。
- 可以通过使用 `const` 定义变量并在构造函数内部定义函数来创建私有属性和方法。这些可以使用 getter 和 setter 函数公开。
- 猴子补丁是通过扩展内置对象的原型来向其添加方法的过程。应谨慎进行，因为这可能会导致内置对象工作方式出现意外行为。
- mixin 方法可用于在不创建继承链的情况下从其他对象添加属性和方法。
- 如果方法返回对 `this` 的引用，则可以将它们链接在一起并按顺序调用。

