

## 构建 SimpleHttpComponent 组件定义

首先我们要导入几个模块，然后为我们的 @Component 指定一个选择器：

```
code/http/src/app/simple-http/simple-http.component.ts

import { Component, OnInit } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Component({
  selector: 'app-simple-http',
  templateUrl: './simple-http.component.html'
})
export class SimpleHttpComponent implements OnInit {
  data: Object;
  loading: boolean;

  constructor(private http: HttpClient) {}
}
```

## 构建 SimpleHttpComponent 模板

接下来我们构建视图：

```
code/http/src/app/simple-http/simple-http.component.html

<h2>Basic Request:</h2>
<button type="button" (click)="makeRequest()">Make Request</button>
<div *ngIf="loading">loading...</div>
<pre>{{data | json}}</pre>
```

我们的模板有三个有趣的部分：

- 1. 按钮
- 2. 加载指示器
- 3. 数据

在按钮上我们绑定 (click) 来调用控制器中的 makeRequest 函数，我们稍后会定义它。

我们想向用户指示请求正在加载，因此如果实例变量 loading 为 true，我们将使用 ngIf 显示 loading...。

数据是一个对象。调试对象的好方法是像这里一样使用 json 管道。我们将其放在 pre 标签中，以获得漂亮、易读的格式。

## 构建 SimpleHttpComponent 控制器

我们首先为 SimpleHttpComponent 定义一个新类：

```
code/http/src/app/simple-http/simple-http-component.ts
export class SimpleHttpComponent implements OnInit {
  data: Object;
  loading: boolean;
}
```

我们有两个实例变量：data 和 loading。它们分别用于 API 返回值和加载指示器。

接下来我们定义构造函数：

```
code/http/src/app/simple-http/simple-http-component.ts
constructor(private http: HttpClient) {}
```

构造函数体为空，但我们注入了一个关键模块：HttpClient。

> 请记住，当我们在 public http: HttpClient 中使用 public 关键字时，TypeScript 会将 http 分配给 this.http。这是以下内容的简写：
> // other instance variables here
> http: HttpClient;
> constructor(http: HttpClient) {
>   this.http = http;
> }

现在让我们通过实现 makeRequest 函数来发出第一个 HTTP 请求：

```
code/http/src/app/simple-http/simple-http.component.ts

16 makeRequest(): void {
17 this.loading = true;
18 this.http
19 .get('https://jsonplaceholder.typicode.com/posts/1')
20 .subscribe(data => {
21 this.data = data;
22 this.loading = false;
23 });
24 }
```

当我们调用 makeRequest 时，首先要做的是将 this.loading 设置为 true。这将打开视图中的加载指示器。

发出 HTTP 请求很简单：我们调用 this.http.get 并传递我们要发送 GET 请求的 URL。

http.get 返回一个 Observable。我们可以使用 subscribe 来订阅更改（类似于使用 Promise 的 then）。

```
code/http/src/app/simple-http/simple-http.component.ts

18 this.http
19 .get('https://jsonplaceholder.typicode.com/posts/1')
20 .subscribe(data => {
```

当我们的 http.request 从服务器返回时，流将发出一个 Response 对象。我们使用 json 提取响应主体作为 Object，然后将 this.data 设置为该 Object。

既然我们有了响应，就不再加载了，因此我们将 this.loading 设置为 false

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_241_0.png)

.subscribe 还可以通过向第二个和第三个参数传递函数来处理失败和流完成。在生产应用中，处理这些情况也是个好主意。也就是说，如果请求失败（即流发出错误），也应该将 this.loading 设置为 false。

### 完整的 SimpleHttpComponent

我们的 SimpleHttpComponent 完整代码如下：

```
code/http/src/app/simple-http/simple-http.component.ts

import { Component, OnInit } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Component({
  selector: 'app-simple-http',
  templateUrl: './simple-http.component.html'
})
export class SimpleHttpComponent implements OnInit {
  data: Object;
  loading: boolean;

  constructor(private http: HttpClient) {}

  ngOnInit() {
    this.makeRequest();
  }

  makeRequest(): void {
    this.loading = true;
    this.http
      .get('https://jsonplaceholder.typicode.com/posts/1')
      .subscribe(data => {
        this.data = data;
        this.loading = false;
      });
  }
}
```

## 编写 YouTubeSearchComponent

上一个示例是将 API 服务器的数据获取到代码中的一种最小方式。现在让我们尝试构建一个更复杂的示例。

在本节中，我们将构建一种在输入时搜索 YouTube 的方法。当搜索返回时，我们将显示视频缩略图结果列表，以及每个视频的描述和链接。

当我搜索 "cats playing ipads" 时会发生什么，截图如下：

### YouTube 搜索

猫在玩 [ipad]

- 有趣的猫在 iPad 上玩耍 - 2015 年有趣合集
- 动物在 iPad 上玩耍合集
- 可爱的猫试图从 iPad 上抓老鼠
- Charlie The Cat - 小猫玩 iPad 2
- 猫在玩“猫游戏”使用 Apple iPad
- 当老虎玩 iPad - 猫游戏失控！狮子、薮猫等
- 猫在玩 iPad - Friskies 猫游戏
- 可爱的猫在 iPad 上玩耍

我能让我的猫写 Angular 吗？

在本示例中，我们将编写以下几项：

- 1. SearchResult 对象，用于保存我们想要从每个结果中获取的数据
- 2. YouTubeSearchService，用于管理对 YouTube 的 API 请求，并将结果转换为 SearchResult [] 的流
- 3. SearchBoxComponent，在用户输入时调用 YouTube 服务
- 4. SearchResultComponent，用于渲染特定的 SearchResult
- 5. YouTubeSearchComponent，将封装我们的整个 YouTube 搜索应用并渲染结果列表

让我们逐一处理每个部分。

> Patrick Stapleton 有一个名为 angular2-webpack-starter³ 的出色仓库。该仓库中有一个 RxJS 示例，可自动补全 GitHub 仓库。本节中的一些想法灵感来自该示例。这是一个很棒的项目，包含大量示例，你应该去看看。

### 编写 SearchResult

首先让我们编写一个基本的 SearchResult 类。这个类只是一种方便的方式，用于存储我们从搜索结果中感兴趣的特定字段。

```
code/http/src/app/you-tube-search/search-result.model.ts
/**
 * SearchResult is a data-structure that holds an individual
 * record from a YouTube video search
 */
export class SearchResult {
  id: string;
  title: string;
  description: string;
  thumbnailUrl: string;
  videoUrl: string;

  constructor(obj?: any) {
    this.id        = obj && obj.id        || null;
    this.title     = obj && obj.title     || null;
    this.description = obj && obj.description || null;
    this.thumbnailUrl = obj && obj.thumbnailUrl || null;
    this.videoUrl   = obj && obj.videoUrl   || null;
    this.videoUrl = `https://www.youtube.com/watch?v=${this.id}`;
  }
}
```

这种采用 obj?: any 的模式让我们可以模拟关键字参数。其思路是，我们可以创建一个新的 SearchResult，只需传入一个包含要指定的键的对象即可。

这里需要指出的一点是，我们使用硬编码的 URL 格式来构建 videoUrl。如果需要，你可以将其更改为接受更多参数的函数，或者直接在视图中使用 video id 来构建此 URL。

## 编写 YouTubeSearchService

### API

在本示例中，我们将使用 YouTube v3 搜索 API^2。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_245_0.png)

要使用此 API，你需要一个 API 密钥。我在示例代码中包含了一个你可以使用的 API 密钥。但是，当你阅读此内容时，可能会发现它已超过速率限制。如果发生这种情况，你需要申请自己的密钥。

要申请自己的密钥，请参阅此文档^3。为简单起见，我注册了一个服务器密钥，但如果你打算将 JavaScript 代码放在线上，则可能应该使用浏览器密钥。

我们将为 YouTubeSearchService 设置两个常量，分别映射到我们的 API 密钥和 API URL：

```
let YOUTUBE_API_KEY: string = "XXX_YOUR_KEY_HERE_XXX";
let YOUTUBE_API_URL: string = "https://www.googleapis.com/youtube/v3/search";
```

最终我们将想要测试我们的应用。在测试时，我们发现的一点是，我们并不总是想针对生产环境进行测试 - 我们通常想针对暂存环境或开发 API 进行测试。

为了帮助进行此环境配置，我们可以做的一件事是将这些常量设为可注入。

为什么要将这些常量注入，而不是以常规方式使用它们？因为如果我们使它们可注入，我们就可以

*https://developers.google.com/youtube/v3/docs/search/list

*https://developers.google.com/youtube/registering_an_application#Create_API_Keys

