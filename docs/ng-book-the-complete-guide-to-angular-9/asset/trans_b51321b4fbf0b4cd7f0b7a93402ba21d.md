

44 </div>
45 </div>
46 </div>
47 </div>
48 </div>

## 搜索字段

让我们来拆解一下HTML模板。

这第一部分将包含搜索字段：

```
code/routes/music/src/app/search/search.component.html

3 <p>
4   <input type="text" #newquery
5     [value]="query"
6     (keydown.enter)="submit(newquery.value)">
7   <button (click)="submit(newquery.value)">Search</button>
8 </p>
```

这里我们有输入字段，并将其DOM元素的value属性绑定到我们组件的query属性。

我们还为这个元素提供了一个名为#newquery的模板变量。现在我们可以在模板代码中通过newquery.value访问这个输入的值。

按钮将触发组件的submit方法，并将输入字段的值作为参数传递。

我们还希望在用户按下“Enter”时触发submit，因此我们在输入上绑定keydown.enter事件。

## 搜索结果和链接

下一部分显示结果。我们依赖NgFor指令来遍历结果对象中的每个曲目：

```
code/routes/music/src/app/search/search.component.html

18		<div class="row">
19			<div class="col-sm-6 col-md-4" *ngFor="let t of results">
20				<div class="thumbnail">
```

对于每个曲目，我们显示艺术家名称：

```
code/routes/music/src/app/search/search.component.html

24			<h3>
25				<a [routerLink]="['/artists', t.artists[0].id]">
26					{{ t.artists[0].name }}
27				</a>
28			</h3>
```

注意我们如何使用RouterLink指令重定向到['/artists', t.artists[0].id]。

这就是我们为给定路由设置路由参数的方式。假设我们有一个id为abc123的艺术家。当点击此链接时，应用程序将导航到/artist/abc123（其中abc123是:id参数）。

稍后我们将展示如何在处理此路由的组件中检索此值。

现在我们显示曲目：

```
code/routes/music/src/app/search/search.component.html

30			<p>
31				<a [routerLink]="['/tracks', t.id]">
32					{{ t.name }}
33				</a>
34			</p>
```

还有专辑：

```
code/routes/music/src/app/search/search.component.html

38   <a [routerLink]="['/albums', t.album.id]">
39       {{ t.album.name }}
40   </a>
41
</h4>
```

## SearchComponent类

让我们先看看构造函数：

```
code/routes/music/src/app/search/search.component.ts

22 export class SearchComponent implements OnInit {
23   query: string;
24   results: Object;
25
26   constructor(private spotify: SpotifyService,
27     private router: Router,
28     private route: ActivatedRoute) {
29     this.route
30     .queryParams
31     .subscribe(params => { this.query = params['query'] || ''; });
32   }
```

这里我们声明了两个属性：

- query用于当前搜索词，以及
- results用于搜索结果

在构造函数中，我们注入了SpotifyService（我们上面创建的）、Router和ActivatedRoute，并将它们作为类的属性。

在我们的构造函数中，我们订阅queryParams属性——这让我们可以访问查询参数，例如搜索词（params['query']）。

在类似http://localhost/#/search?query=cats&order=ascending的URL中，queryParams以对象形式为我们提供参数。这意味着我们可以用params['order']访问order（在此例中为ascending）。

还要注意queryParams与route.params不同。route.params匹配路由中的参数，而queryParams匹配查询字符串中的参数。

在这种情况下，如果没有query参数，我们将this.query设置为空字符串。

## search

在我们的SearchComponent中，我们将调用SpotifyService并呈现结果。有两种情况我们想要运行搜索：

当用户：

- - 输入搜索查询并提交表单
- - 使用查询参数中的给定URL导航到此页面（例如，有人共享了链接或收藏了页面）

为了执行这两种情况的实际搜索，我们创建search方法：

```
code/routes/music/src/app/search/search.component.ts

43 search(): void {
44   console.log('this.query', this.query);
45   if (!this.query) {
46     return;
47   }
48
49   this.spotify
50     .searchTrack(this.query)
51     .subscribe((res: any) => this.renderResults(res));
52 }
```

search函数使用this.query的当前值来知道搜索什么。因为我们在构造函数中订阅了queryParams，我们可以确定this.query始终具有最新的值。

然后我们订阅searchTrack Observable，每当发出新结果时，我们就调用renderResults。

```
code/routes/music/src/app/search/search.component.ts

54   renderResults(res: any): void {
55     this.results = null;
56     if (res && res.tracks && res.tracks.items) {
57       this.results = res.tracks.items;
58     }
59   }
```

我们将results声明为组件属性。每当其值更改时，视图将由Angular自动更新。

## 页面加载时搜索

如上所述，如果URL包含搜索查询，我们希望能够直接跳转到结果。

为此，我们将实现Angular路由器提供的一个钩子，在我们的组件初始化时运行。

> 但这不就是构造函数的用途吗？嗯，是的也不是。是的，构造函数用于初始化值，但如果你想编写良好、可测试的代码，你希望尽量减少构造对象的副作用。所以请记住，你应该始终将组件的初始化逻辑放在下面这样的钩子中。

以下是ngOnInit方法的实现：

```
code/routes/music/src/app/search/search.component.ts

34   ngOnInit(): void {
35     this.search();
36   }
```

要使用ngOnInit，我们导入了OnInit类并声明我们的组件实现OnInit。

如你所见，我们只是在这里执行搜索。由于我们搜索的术语来自URL，所以没问题。

## submit

现在让我们看看当用户提交表单时我们做什么。

```
code/routes/music/src/app/search/search.component.ts
38 submit(query: string): void {
39   this.router.navigate(['search'], { queryParams: { query: query } })
40   .then(_ => this.search());
41 }
```

我们手动告诉路由器导航到搜索路由，并提供一个查询参数，然后执行实际搜索。

这样做有一个很大的好处：如果我们重新加载浏览器，我们将看到相同的搜索结果被呈现。我们可以说我们正在**将搜索词持久化到URL中**。

## 把所有内容放在一起

以下是SearchComponent类的完整列表：

```
code/routes/music/src/app/search/search.component.ts
1 /**
2  * Angular
3  */
4
5 import { Component, OnInit } from '@angular/core';
6 import {
7   Router,
8   ActivatedRoute,
9 } from '@angular/router';
10
11 /* Services
12 */
13 import { SpotifyService } from './../spotify.service';
14
15 @Component({
16   selector: 'app-search',
17   templateUrl: './search.component.html',
18   styleUrls: ['./search.component.css']
19 })
20 export class SearchComponent implements OnInit {
21   query: string;
22   results: Object;
23
24   constructor(private spotify: SpotifyService,
25     private router: Router,
26     private route: ActivatedRoute) {
27     this.route
28     .queryParams
29     .subscribe(params => { this.query = params['query'] || ''; });
30   }
31
32   ngOnInit(): void {
33     this.search();
34   }
35
36   submit(query: string): void {
37     this.router.navigate(['search'], { queryParams: { query: query } })
38     .then(_ => this.search());
39   }
40
41   search(): void {
42     console.log('this.query', this.query);
43     if (!this.query) {
44       return;
45     }
46
47     this.spotify
48       .searchTrack(this.query)
49       .subscribe((res: any) => this.renderResults(res));
50   }
51
52   renderResults(res: any): void {
53     this.results = null;
54     if (res && res.tracks && res.tracks.items) {
55       this.results = res.tracks.items;
56     }
57   }
58 }
```

## 尝试搜索

现在我们已经完成了搜索的代码，让我们试一下：

