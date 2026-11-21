

```
code/http/src/app/you-tube-search/you-tube-search.component.before.spec.ts

66 req.flush({
67 items: [
68 {
69 id: { videoId: 'VIDEO_ID' },
70 snippet: {
71 title: 'TITLE',
72 description: 'DESCRIPTION',
73 thumbnails: {
74 high: { url: 'THUMBNAIL_URL' }
75 }
76 }
77 ]
78 }
79 });
```

如果你之前注意到，我们正在使用 fakeAsync，它要求我们通过调用 tick() 手动同步异步代码。当我们在这里这样做时，我们期望搜索已执行完毕，并且我们的 res 变量有值。

现在是评估该值的时候了：

```
code/http/src/app/you-tube-search/you-tube-search.component.before.spec.ts

83 const video = res[0];
84 expect(video.id).toEqual({ 'VIDEO_ID' });
85 expect(video.title).toEqual('TITLE');
86 expect(video.description).toEqual('DESCRIPTION');
87 expect(video.thumbnailUrl).toEqual('THUMBNAIL_URL');
```

我们正在从响应列表中获取第一个元素。我们知道它是 SearchResult，因此我们现在正在检查每个属性是否根据我们提供的响应正确设置：id、title、description 和 thumbnail URL 应该全部匹配。

至此，我们在编写此测试时完成了第一个目标。但是，我们不是刚说过，拥有一个巨大的 it 方法和太多的 expect 是测试代码异味吗？

确实如此，所以在继续之前，让我们重构这段代码，以便更轻松地进行隔离断言。

在我们的 describe('search', ...) 中添加以下辅助函数：

```
code/http/src/app/you-tube-search/you-tube-search.component.spec.ts

81 function search(term: string, response: any, callback) {
82   return inject(
83     [YouTubeSearchService, HttpTestingController],
84     fakeAsync((service, httpMock) => {
85       let res;
86
87       // search
88       service.search(term).subscribe(_res => {
89         res = _res;
90       });
91
92       const req = httpMock.expectOne({ method: 'GET' });
93       req.flush(response);
94       tick();
95
96       callback(req.request, res);
97     })
98   );
99 }
```

让我们看看这个函数的作用：它使用 inject 和 fakeAsync 来执行我们之前所做的相同操作，但以可配置的方式。我们接受一个搜索词、一个响应和一个回调函数。我们使用这些参数以搜索词调用 search 方法，设置假响应，并在请求完成后调用回调函数，提供请求和响应对象。

这样一来，我们的测试只需调用该函数并检查其中一个对象即可。

让我们将之前的测试拆分为四个测试，每个测试一个特定的响应方面：

```
code/http/src/app/you-tube-search/you-tube-search.component.spec.ts

101 it(
102 'parses YouTube video id',
103 search('hey', defaultResponse, (req, res) => {
104 const video = res[0];
105 expect(video.id).toEqual('VIDEO_ID');
106 });
107 });
108
109 it(
110 'parses YouTube video title',
111 search('hey', defaultResponse, (req, res) => {
112 const video = res[0];
113 expect(video.title).toEqual('TITLE');
114 });
115 });
116
117 it(
118 'parses YouTube video description',
119 search('hey', defaultResponse, (req, res) => {
120 const video = res[0];
121 expect(video.description).toEqual('DESCRIPTION');
122 });
123 });
124
125 it(
126 'parses YouTube video thumbnail',
127 search('hey', defaultResponse, (req, res) => {
128 const video = res[0];
129 expect(video.description).toEqual('DESCRIPTION');
130 });
131 });
```

看起来不错吗？小而专注的测试，每个只测试一件事。太棒了！

现在应该非常容易为我们剩下的目标添加测试了：

### code/http/src/app/you-tube-search/you-tube-search.component.spec.ts

```
it(
  'sends the query',
  search('term', defaultResponse, (req, res) => {
    expect(req.url).toContain('q=term');
  });
});

it(
  'sends the API key',
  search('term', defaultResponse, (req, res) => {
    expect(req.url).toContain('key=YOUTUBE_API_KEY');
  });
});

it(
  'uses the provided YouTube URL',
  search('term', defaultResponse, (req, res) => {
    expect(req.url).toMatch(/^YOUTUBE_API_URL\//);
  });
});
```

随意根据需要添加更多测试。例如，你可以添加一个测试，用于响应中有多个项目且具有不同属性的情况。看看你能否找到代码中其他想要测试的方面。

## 结论

Angular 团队在将测试直接构建到 Angular 中方面做得很出色。测试我们应用程序的所有方面都很容易：从控制器到服务、表单和 HTTP。即使是测试以前难以测试的异步代码，现在也变得轻而易举。

## 将 AngularJS 1.x 应用转换为 Angular

如果你使用 Angular 已经有一段时间，那么你很可能已经有生产环境的 AngularJS 1 应用了。Angular 很棒，但我们无法放下一切，将整个生产应用全部用 Angular 重写。我们需要一种逐步升级 AngularJS 1 应用的方法。幸运的是，Angular 提供了一种极好的方法来做到这一点。

AngularJS 1（ng1）和 Angular（ng2）之间的互操作性非常出色。在本章中，我们将讨论如何通过编写混合应用将 ng1 应用升级到 ng2。混合应用是同时运行 ng1 和 ng2（并且我们可以在它们之间交换数据）。

### 外围概念

当我们谈论 AngularJS 1 和 Angular 之间的互操作性时，涉及很多外围概念。例如：

**将 AngularJS 1 概念映射到 Angular：** 从高层次来看，ng2 组件是 ng1 指令。我们在两者中都使用服务。但是，本章是关于同时使用 ng1 和 ng2，因此我们假设你对两者都有基本了解。如果你没有大量使用 ng2，请在阅读本章之前先查阅关于 Angular 工作原理的章节。

**为 ng2 做好 ng1 应用的准备：** AngularJS 1.5 提供了一个新的 .component 方法来创建“组件指令”。.component 是开始为 ng2 做好 ng1 应用准备的好方法。此外，创建精瘦控制器（或彻底禁止它们⁴⁰）是重构 ng1 应用的好方法，以便更容易与 ng2 集成。

为 ng1 应用做准备的另一种方法是减少或消除双向数据绑定的使用，转而采用单向数据流。部分地，你可以通过减少

40 http://teropa.info/blog/2014/10/24/how-ive-improved-my-angular-apps-by-banning-ng-controller.html

这些想法很重要，值得进一步探讨。但是，本章不会广泛介绍升级前重构的最佳实践。

相反，我们将讨论以下内容：

**编写混合 ng1/ng2 应用：** ng2 提供了一种引导 ng1 应用，然后编写 ng2 组件和服务的方法。你可以编写与 ng1 组件混合的 ng2 组件，并且它“开箱即用”。此外，依赖注入系统支持在 ng1 和 ng2 之间传递（双向），因此你可以编写在 ng1 或 ng2 中运行的服务。

最棒的是？变更检测在 Zones 中运行，因此你不需要调用 $scope.apply() 或过多担心变更检测。

### 我们正在构建的内容

在本章中，我们将转换一个名为“Interest”的应用——它是一个类似 Pinterest 的克隆应用。其理念是你可以保存一个“Pin”，即带有图片的链接。Pins 将以列表形式显示，你可以对 Pin 进行“收藏”（或取消收藏）。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_658_0.png)

我们完成的类似 Pinterest 的应用

你可以在示例代码下载的 code/upgrade/ng1 和 code/conversion/hybrid 目录下找到 ng1 版本和完成的混合版本的完整代码。

混合应用使用 Angular CLI 编写。要运行它，请切换到该目录并输入：

```
1: npm install
2: npm start
```

在深入之前，让我们为 ng1 和 ng2 之间的互操作性设置场景。

### 将 AngularJS 1 映射到 Angular

从高层次来看，AngularJS 1 的五个主要部分是：

- 指令
- 控制器
- 作用域
- 服务
- 依赖注入

Angular 对此列表做出了重大改变。你可能听说过，在 2014 年 ngEurope 上，Angular 核心团队的 Igor 和 Tobias 宣布他们正在废除 AngularJS 1 中的几个“核心”理念（视频在此(14)）。具体来说，他们宣布 Angular 正在废除：

- $scope（默认双向绑定）
- 指令定义对象
- 控制器
- angular.module

(14)https://www.youtube.com/watch?v=gNmWybAyBHI

