

<button (click)="addArticle(newtitle, newlink)"
    class="ui positive right floated button">
    Submit link
</button>

现在，当点击按钮时，将调用一个名为 addArticle() 的函数，我们需要在 AppComponent 类中定义它。现在就来做：

code/first-app/angular-reddit/src/app/app.component.ts

```typescript
export class AppComponent {
  addArticle(title: HTMLInputElement, link: HTMLInputElement): boolean {
    console.log(`Adding article title: ${title.value} and link: ${link.value}`);
    return false;
  }
}
```

将 addArticle() 函数添加到 AppComponent，并将 (click) 事件添加到 <button /> 元素后，点击按钮时将调用该函数。请注意，addArticle() 函数可以接受两个参数：title 和 link 参数。我们需要修改模板按钮，将这些参数传递给 addArticle() 的调用。

我们通过在表单的输入元素上添加特殊语法来填充模板变量来实现这一点。我们的模板将如下所示：

code/first-app/angular-reddit/src/app/app.component.html

```html
<form class="ui large form segment">
  <h3 class="ui header">Add a Link</h3>

  <div class="field">
    <label for="title">Title:</label>
    <input name="title" id="title" #newtitle> <!-- changed -->
  </div>
  <div class="field">
    <label for="link">Link:</label>
    <input name="link" id="link" #newlink> <!-- changed -->
  </div>

  <!-- added this button -->
  <button (click)="addArticle(newtitle, newlink)"
    class="ui positive right floated button">
    Submit link
  </button>
</form>
```

请注意，在 input 标签中我们使用了 #（井号）来告诉 Angular 将这些标签分配给一个局部变量。通过将 #newtitle 和 #newlink 添加到相应的 <input /> 元素中，我们可以将它们作为变量传递给按钮上的 addArticle() 函数！

回顾一下我们所做的工作，我们做了四项更改：

- 1. 在我们的标记中创建了一个按钮标签，向用户显示点击位置
- 2. 我们创建了一个名为 addArticle 的函数，定义点击按钮时要执行的操作
- 3. 我们在按钮上添加了 (click) 属性，表示“按下此按钮时调用函数 addArticle”。
- 4. 我们将 #newtitle 和 #newlink 属性添加到了 <input> 标签

让我们按逆序介绍每个步骤：

## 将输入绑定到值

请注意，在我们的第一个 input 标签中，有以下内容：

```html
<input name="title" #newtitle>
```

此标记告诉 Angular 将此 <input> 绑定到变量 newtitle。#newtitle 语法称为 resolve。其效果是使变量 newtitle 在此视图的表达式中可用。

newtitle 现在是一个表示此 input DOM 元素的对象（具体来说，类型是 HTMLInputElement）。因为 newtitle 是一个对象，这意味着我们使用 newtitle.value 来获取 input 标签的值。

同样，我们将 #newlink 添加到另一个 <input> 标签，以便我们也能从中提取值。

## 将操作绑定到事件

在我们的按钮标签上添加 (click) 属性，以定义点击按钮时应发生的情况。当 (click) 事件发生时，我们使用两个参数 newtitle 和 newlink 调用 addArticle。这个函数和两个参数来自哪里？

- 1. addArticle 是我们组件定义类 AppComponent 上的一个函数
- 2. newtitle 来自我们名为 title 的 <input> 标签上的 resolve (#newtitle)
- 3. newlink 来自我们名为 link 的 <input> 标签上的 resolve (#newlink)

综合起来：

```html
<button (click)="addArticle(newtitle, newlink)"
    class="ui positive right floated button">
    Submit link
</button>
```

> 标记 class="ui positive right floated button" 来自 Semantic UI，它为按钮提供了宜人的绿色。

## 定义操作逻辑

在我们的 AppComponent 类中，我们定义了一个名为 addArticle 的新函数。它接受两个参数：title 和 link。同样，重要的是要意识到 title 和 link 都是 HTMLInputElement 类型的对象，而不是输入值本身。要从输入中获取值，我们需要调用 title.value。目前，我们只是将这些参数输出到 console.log。

code/first-app/angular-reddit/src/app/app.component.ts

```typescript
addArticle(title: HTMLInputElement, link: HTMLInputElement): boolean {
    console.log(`Adding article title: ${title.value} and link: ${link.value}`);
    return false;
}
```

请注意，我们再次使用了反引号字符串。这是 ES6 的一个非常实用的功能：反引号字符串会展开模板变量！

在这里，我们将 ${title.value} 放入字符串中，这将被字符串中的 title.value 的值所替换。

## 试试看！

现在，当你点击提交按钮时，可以看到消息已打印到控制台：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_73_0.png)

点击按钮

## 添加文章组件

现在我们有一个提交新文章的表单，但我们在任何地方都没有显示新文章。因为每个提交的文章都将在页面上显示为列表，这非常适合作为一个新组件。

让我们创建一个新组件来表示单个提交的文章。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_74_0.png)

为此，让我们使用 `ng` 工具生成一个新组件：

```
ng generate component article
```

定义这个新组件有三个部分：

- 1. 在模板中定义 ArticleComponent 视图
- 2. 通过用 @Component 注解类来定义 ArticleComponent 属性
- 3. 定义一个组件定义类（ArticleComponent），其中包含我们的组件逻辑

让我们详细讨论每个部分：

## 创建 ArticleComponent 模板

我们使用文件 article.component.html 来定义模板：

code/first-app/angular-reddit/src/app/article/article.component.html

```html
<div class="four wide column center aligned votes">
  <div class="ui statistic">
    <div class="value">
      {{ votes }}
    </div>
    <div class="label">
      Points
    </div>
  </div>
</div>
<div class="twelve wide column">
  <a class="ui large header" href="{{ link }}">
    {{ title }}
  </a>
  <ul class="ui big horizontal list voters">
    <li class="item">
      <a (click)="voteUp()">
        <i class="arrow up icon"></i>
        upvote
      </a>
    </li>
    <li class="item">
      <a (click)="voteDown()">
        <i class="arrow down icon"></i>
        downvote
      </a>
    </li>
  </ul>
</div>
```

这里有很多标记，让我们来分解一下：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_75_0.png)

一个 reddit-article 行

我们有两列：

- 1. 左侧的投票数和
- 2. 右侧的文章信息。

我们分别使用 CSS 类 four wide column 和 twelve wide column 来指定这些列（请记住，这些来自 SemanticUI 的 CSS）。

我们使用模板扩展字符串 {{ votes }} 和 {{ title }} 来显示投票数和标题。这些值来自 ArticleComponent 类的 votes 和 title 属性的值，我们将在一分钟后定义它。

请注意，我们可以在 **属性值** 中使用模板字符串，例如 `a` 标签的 `href`：`href="{{ link }}"`. 在这种情况下，`href` 的值将动态填充为组件类中 `link` 的值。

在我们的 upvote/downvote 链接上，我们有一个操作。我们使用 `(click)` 将 `voteUp()`/`voteDown()` 绑定到各自的按钮。当按下 upvote 按钮时，`voteUp()` 函数将在 `ArticleComponent` 类上被调用（`downvote` 和 `voteDown()` 也是如此）。

## 创建 ArticleComponent

code/first-app/angular-reddit/src/app/article/article.component.ts

```typescript
@Component({
  selector: 'app-article',
  templateUrl: './article.component.html',
  styleUrls: ['./article.component.css'],
})
```

首先，我们使用 `@Component` 定义一个新组件。`selector` 表示该组件通过使用标签 `<app-article>` 放置在页面上（即 selector 是标签名）。

因此，使用此组件最基本的方法是在我们的标记中放置以下标签：

```html
<app-article>
</app-article>
```

页面渲染时，这些标签将保留在我们的视图中。

## 创建 ArticleComponent 定义类

最后，我们创建 `ArticleComponent` 定义类：

