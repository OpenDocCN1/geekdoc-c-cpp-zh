

this.loading.emit(false);
this.results.emit(results);
},
(err: any) => { // on error
console.log(err);
this.loading.emit(false);
},
() => { // on completion
this.loading.emit(false);
}
});
}
}

## 编写 SearchResultComponent

SearchBoxComponent 相当复杂。现在让我们处理一个更简单的组件：SearchResultComponent。SearchResultComponent 的工作是渲染单个 SearchResult。

鉴于我们已经涵盖的内容，这里没有任何新概念，所以让我们一次性看完：

```
import {
  Component,
  OnInit,
  Input
} from '@angular/core';
import { SearchResult } from './search-result.model';

@Component({
  selector: 'app-search-result',
  templateUrl: './search-result.component.html'
})
export class SearchResultComponent implements OnInit {
  @Input() result: SearchResult;
}
```

![单个搜索结果组件](img/1204825bdf4f4cc0b8d4ecb54d2646ee_259_0.png)

```
constructor() { }

ngOnInit() {
}
```

几点说明：

@Component 接收一个名为 result 的输入，我们将把分配给此组件的 SearchResult 放在其中。

模板显示视频的标题、描述和缩略图，然后通过按钮链接到视频。

code/http/src/app/you-tube-search/search-re

```
<div class="col-sm-6 col-md-3">
  <div class="thumbnail">
    <img src="{{result.thumbnailUrl}}">
    <div class="caption">
      <h3>{{result.title}}</h3>
      <p>{{result.description}}</p>
      <p><a href="{{result.videoUrl}}" class="btn btn-default" role="button">Watch</a></p>
    </div>
  </div>
</div>
```

SearchResultComponent 只是将 SearchResult 存储在实例变量 result 中。

## 编写 YouTubeSearchComponent

我们必须实现的最后一个组件是 YouTubeSearchComponent。这是将所有内容连接在一起的组件。

### YouTubeSearchComponent @Component

code/http/src/app/you-tube-search/you-tube-search.component.ts

```
@Component({
  selector: 'app-you-tube-search',
  templateUrl: './you-tube-search.component.html'
})
export class YouTubeSearchComponent implements OnInit {
  results: SearchResult[];
  loading: boolean;
}
```

我们的 @Component 装饰器很简单：使用选择器 app-you-tube-search。

### YouTubeSearchComponent 控制器

在查看模板之前，让我们先看看 YouTubeSearchComponent 控制器：

code/http/src/app/you-tube-search/you-tube-search.component.ts

```
export class YouTubeSearchComponent implements OnInit {
  results: SearchResult[];
  loading: boolean;

  constructor() {
  }

  ngOnInit() {
  }

  updateResults(results: SearchResult[]): void {
    this.results = results;
    // console.log("results:", this.results); // uncomment to take a look
  }
}
```

此组件持有一个实例变量：results，它是 SearchResult 数组。

我们还定义了一个函数：updateResults。updateResults 只是接受传入的任何新 SearchResult[]，并将 this.results 设置为新值。

我们将在模板中同时使用 results 和 updateResults。

### YouTubeSearchComponent 模板

我们的视图需要完成三件事：

- 1. 如果正在加载，显示加载指示器
- 2. 监听 search-box 上的事件
- 3. 显示搜索结果

接下来让我们看看我们的模板。让我们构建一些基本结构，并在标题旁边显示加载 gif：

```
<div class="container">
  <div class="page-header">
    <h1>YouTube Search</h1>
    <img
      style="float: right;"
      *ngIf="loading"
      src="assets/images/loading.gif" />
  </div>
</div>
```

我们只希望在 loading 为 true 时显示此加载图像，因此我们使用 ngIf 来实现该功能。

接下来，让我们看看使用 search-box 的标记：

```
<div class="row">
  <div class="input-group input-group-lg col-md-12">
    <app-search-box
      (loading)="loading = $event"
      (results)="updateResults($event)">
    </app-search-box>
  </div>
</div>
```

这里有趣的是我们如何绑定到 loading 和 results 输出。请注意，我们在这里使用 (output)="action()" 语法。

对于 loading 输出，我们运行表达式 loading = $event。$event 将被 EventEmitter 发出的事件的值所替换。也就是说，在我们的 SearchBoxComponent 中，当我们调用 this.loading.emit(true) 时，$event 将为 true。

同样，对于 results 输出，每当发出一组新结果时，我们都会调用 updateResults() 函数。这会更新我们组件的 results 实例变量。

最后，我们想要获取此组件中的结果列表，并为每个结果渲染一个 search-result：

code/http/src/app/you-tube-search/you-tube-search.component.html

```html
<div class="row">
  <app-search-result
    *ngFor="let result of results"
    [result]="result">
  </app-search-result>
</div>
```

### YouTubeSearchComponent 完整列表

以下是 YouTubeSearchComponent 的完整列表：

code/http/src/app/you-tube-search/you-tube-search.component.ts

```typescript
@Component({
  selector: 'app-you-tube-search',
  templateUrl: './you-tube-search.component.html'
})
export class YouTubeSearchComponent implements OnInit {
  results: SearchResult[];
  loading: boolean;

  constructor() { }

  ngOnInit() { }

  updateResults(results: SearchResult[]): void {
    this.results = results;
    // console.log("results:", this.results); // uncomment to take a look
  }
}
```

以及模板：

```
<div class="container">
  <div class="page-header">
    <h1>YouTube Search</h1>
    <img
      style="float: right;"
      *ngIf="loading"
      src="assets/images/loading.gif" />
  </div>
</div>

<div class="row">
  <div class="input-group input-group-lg col-md-12">
    <app-search-box
      (loading)="loading = $event"
      (results)="updateResults($event)">
    </app-search-box>
  </div>
</div>

<div class="row">
  <app-search-result
    *ngFor="let result of results"
    [result]="result">
  </app-search-result>
</div>
```

搞定了！一个用于 YouTube 视频搜索的可用搜索即显示功能！如果您还没有尝试过，请从代码示例中运行它。

## @angular/common/http API

当然，我们迄今所做的所有 HTTP 请求都只是 GET 请求。了解如何发出其他类型的请求也很重要。

### 发出 POST 请求

使用 @angular/common/http 发出 POST 请求与发出 GET 请求非常相似，只是多了一个参数：请求体。

jsonplaceholder API 还提供了一个方便的 URL 来测试我们的 POST 请求，所以让我们用它来发出 POST 请求：

code/http/src/app/more-http-requests/more-http-requests.component.ts

```
makePost(): void {
  this.loading = true;
  this.http
    .post(
      'https://jsonplaceholder.typicode.com/posts',
      JSON.stringify({
        body: 'bar',
        title: 'foo',
        userId: 1
      })
    )
    .subscribe(data => {
      this.data = data;
      this.loading = false;
    });
}
```

请注意，在第二个参数中，我们将一个对象转换为使用 JSON.stringify 的 JSON 字符串。

37 http://jsonplaceholder.typicode.com

### PUT / PATCH / DELETE / HEAD

还有几种其他常见的 HTTP 请求，我们以类似的方式调用它们。

- http.put 和 http.patch 分别映射到 PUT 和 PATCH，两者都接受 URL 和请求体
- http.delete 和 http.head 分别映射到 DELETE 和 HEAD，两者都接受 URL（无请求体）

以下是我们如何发出 DELETE 请求：

code/http/src/app/more-http-requests/more-http-requests.component.ts

```
makeDelete(): void {
  this.loading = true;
  this.http
    .delete('https://jsonplaceholder.typicode.com/posts/1')
    .subscribe(data => {
      this.data = data;
      this.loading = false;
    });
}
```

### 自定义 HTTP 标头

假设我们想要创建一个使用特殊 X-API-TOKEN 标头的 GET 请求。我们可以这样创建带有此标头的请求：

code/http/src/app/more-http-requests/more-http-requests.component.ts

```
makeHeaders(): void {
  const headers: HttpHeaders = new HttpHeaders({
    'X-API-TOKEN': 'ng-book'
  });
}

const req = new HttpRequest(
  'GET',
  'https://jsonplaceholder.typicode.com/posts/1',
  {
    headers: headers
  }
);

this.http.request(req).subscribe(data => {
  this.data = data['body'];
});
```

