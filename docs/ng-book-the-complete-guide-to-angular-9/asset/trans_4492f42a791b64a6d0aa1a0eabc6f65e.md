

用于从文章读取模板标签。也就是说，之前我们有 {{ votes }}，现在需要将其改为 {{ article.votes }}，title 和 link 也是同样的道理：

```
<div class="four wide column centered votes">
  <div class="ui statistic">
    <div class="value">
      {{ article.votes }}
    </div>
    <div class="label">
      Points
    </div>
  </div>
</div>

<div class="twelve wide column">
  <div class="ui large header" href="{{ article.link }}">
    {{ article.title }}
  </a>
</div>
<ul class="ui big horizontal list voters">
  <li class="item">
    <a href (click)="voteUp()">
      <i class="arrow up icon"></i>
      upvote
    </a>
  </li>
  <li class="item">
    <a href (click)="voteDown()">
      <i class="arrow down icon"></i>
      downvote
    </a>
  </li>
</ul>
</div>
```

刷新浏览器，一切仍然正常工作。

这种情况更好一些，但我们的代码中仍有问题：我们的 voteUp 和 voteDown 方法通过直接修改文章的内部属性，破坏了 Article 类的封装性。

> voteUp 和 voteDown 目前违反了得墨忒耳定律（Law of Demeter），该定律指出，给定对象应尽可能少地了解其他对象的结构或属性。

问题在于，我们的 ArticleComponent 组件过多地了解了 Article 类的内部实现。为修复这个问题，让我们在 Article 类上添加 voteUp 和 voteDown 方法（我们还会添加一个 domain 函数，稍后会讨论）：

code/first-app/angular-reddit/src/app/article/article.model.ts

```
export class Article {
  title: string;
  link: string;
  votes: number;

  constructor(title: string, link: string, votes?: number) {
    this.title = title;
    this.link = link;
    this.votes = votes || 0;
  }

  voteUp(): void {
    this.votes += 1;
  }

  voteDown(): void {
    this.votes -= 1;
  }

  // domain() is a utility function that extracts
  // the domain from a URL, which we'll explain shortly
  domain(): string {
    try {
      // e.g. http://foo.com/path/to/bar
      const domainAndPath: string = this.link.split('//')[1];
      // e.g. foo.com/path/to/bar
      return domainAndPath.split('/')[0];
    } catch (err) {
      return null;
    }
  }
}
```

然后我们可以修改 ArticleComponent 来调用这些方法：

code/first-app/angular-reddit/src/app/article/article.component.ts

```typescript
export class ArticleComponent implements OnInit {
  @HostBinding('attr.class') cssClass = 'row';
  article: Article;

  constructor() {
    this.article = new Article(
      'Angular',
      'http://angular.io',
      10);
  }

  voteUp(): boolean {
    this.article.voteUp();
    return false;
  }

  voteDown(): boolean {
    this.article.voteDown();
    return false;
  }

  ngOnInit() {
  }
}
```

## 为什么模型和组件中都有 voteUp 函数？

之所以在两个类中都有 voteUp() 和 voteDown()，是因为每个函数的作用略有不同。其思想是，ArticleComponent 上的 voteUp() 与组件视图相关，而 Article 模型上的 voteUp() 定义了模型中发生哪些变更。

也就是说，它允许 Article 类封装在投票发生时模型中应该发生哪些功能。在“真实”的应用中，Article 模型的内部可能会更复杂，例如向 Web 服务器发出 API 请求，而你不希望在组件控制器中包含这种特定于模型的代码。

同样地，在 ArticleComponent 中我们返回 false；作为一种表示“不传播事件”的方式——这是视图特定的逻辑，我们不应允许 Article 模型的 voteUp() 函数了解这种视图特定的 API。也就是说，Article 模型应独立于特定视图来允许投票。

重新加载浏览器后，我们会发现一切工作方式相同，但现在代码更清晰、更简单。

> 现在查看我们的 ArticleComponent 组件定义：它非常简短！我们将大量逻辑从组件移到了模型中。这里对应的 MVC 准则可能是“胖模型，瘦控制器”（Fat Models, Skinny Controllers）。其思想是，我们希望将大部分逻辑移到模型中，以便组件只做最少的工作。

## 存储多篇文章

让我们编写允许拥有多篇文章列表的代码。

首先，让我们修改 AppComponent 以拥有一组文章：

code/first-app/angular-reddit/src/app/app.component.ts

```
import { Component } from '@angular/core';
import { Article } from './article/article.model'; // <-- import this

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  articles: Article[]; // <-- component property

  constructor() {
    this.articles = [
      new Article('Angular', 'http://angular.io', 3),
      new Article('Fullstack', 'http://fullstack.io', 2),
      new Article('Angular Homepage', 'http://angular.io', 1),
    ];
  }
}
```

> 请注意，上面的代码块并不是 AppComponent 类的完整内容。我们还有 addArticle 函数。

请注意，我们的 AppComponent 中有这样一行：

```
articles: Article[];
```

Article[] 可能看起来有点陌生。我们在这里说 articles 是一个 Article 数组。另一种写法是 Array<Article>。这种模式的术语是泛型（generics）。这是 Java、C# 等语言中常见的概念。其思想是，我们的集合（数组）是有类型的。也就是说，数组是一个只会保存 Article 类型对象的集合。

为了能够访问 Article 类，我们首先需要导入它，就像上面所做的那样。

我们通过在构造函数中设置 this.articles 来填充这个数组：

code/first-app/angular-reddit/src/app/app.component.ts

```
constructor() {
  this.articles = [
    new Article('Angular', 'http://angular.io', 3),
    new Article('Fullstack', 'http://fullstack.io', 2),
    new Article('Angular Homepage', 'http://angular.io', 1),
  ];
}
```

## 使用输入配置 ArticleComponent

现在我们有了一组 Article 模型，如何将它们传递给 ArticleComponent 组件？

这里我们再次使用输入。之前我们的 ArticleComponent 类定义如下：

code/first-app/angular-reddit/src/app/article/article.component.ts

```
export class ArticleComponent implements OnInit {
  @HostBinding('attr.class') cssClass = 'row';
  article: Article;
  constructor() {
    this.article = new Article(
      'Angular',
      'http://angular.io',
      10);
  }
}
```

这里的问题是，我们在构造函数中硬编码了特定的 Article。创建组件的目的不仅是封装，还有可重用性。

我们真正想要做的是配置要显示的 Article。例如，如果我们有两篇文章 article1 和 article2，我们希望能够通过将 Article 作为“参数”传递给组件来复用 app-article 组件，如下所示：

```
1 <app-article [article]="article1"></app-article>
2 <app-article [article]="article2"></app-article>
```

Angular 允许我们通过在组件的属性上使用 Input 装饰器来实现这一点：

```
1 class ArticleComponent {
2   @Input() article: Article;
3   ... }
```

现在，如果我们在变量 myArticle 中有一个 Article，就可以在视图中将其传递给 ArticleComponent。请记住，我们可以通过将变量用方括号 [variableName] 包围来在元素中传递变量，如下所示：

```
1 <app-article [article]="myArticle"></app-article>
```

请注意这里的语法：我们将输入的名称放在方括号中，如：[article]，而属性的值是我们想要传递给该输入的内容。

然后，这一点很重要，ArticleComponent 实例上的 this.article 将被设置为 myArticle。我们可以将变量 myArticle 视为作为参数（即输入）传递给我们的组件。

下面是我们使用 @Input 的 ArticleComponent 组件的当前样子：

code/first-app/angular-reddit/src/app/article/article.component.ts

```
1 import {
2   Component,
3   OnInit,
4   Input,
5   HostBinding
6 } from '@angular/core';
7 import { Article } from './article.model'; // <-- added
8
9 @Component({
10   selector: 'app-article',
11   templateUrl: './article.component.html',
12   styleUrls: ['./article.component.css']
13 })
14 export class ArticleComponent implements OnInit {
```

