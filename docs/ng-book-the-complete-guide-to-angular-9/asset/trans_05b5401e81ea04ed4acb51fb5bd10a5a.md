
这个测试最终也与我们迄今编写的测试非常相似。让我们回顾一下这个测试的作用：

- 它通过在启动新 HTTP 连接时添加回调来挂钩 HTTP 生命周期
- 它为连接预期使用的 URL（包括查询类型和搜索词）设置预期
- 它调用我们正在测试的方法 searchTrack
- 然后它告诉 Angular 完成所有挂起的异步调用
- 最后它断言我们得到了预期的响应

本质上，测试服务时我们的目标应该是：

- 1. 使用存根或模拟对象隔离所有依赖项
- 2. 对于异步调用，使用 fakeAsync 和 tick 确保它们已完成
- 3. 调用你正在测试的服务方法
- 4. 断言方法返回的值与我们预期的相符

现在让我们继续讨论通常使用服务的类：组件。

## 测试路由到组件

测试组件时，我们可以：

- 1. 编写从外部与组件交互的测试，传入属性并检查标记受到的影响，或者
- 2. 测试单个组件方法及其输出。

这些测试策略分别称为黑盒测试和白盒测试。在本节中，我们将看到两者的结合。

我们将首先为 ArtistComponent 类编写测试，这是我们拥有的较简单的组件之一。这组初始测试将测试组件的内部，因此属于白盒测试类别。

在深入之前，让我们回顾一下 ArtistComponent 的作用：

在类构造函数中，我们首先要做的是从 routeParams 集合中检索 id：

```
code/routes/music/src/app/artist/artist.component.ts

constructor(private route: ActivatedRoute, private spotify: SpotifyService,
    private location: Location) {
    route.params.subscribe(params => { this.id = params['id']; });
}
```

有了这个，我们就遇到了第一个障碍。在没有可用运行路由器的情况下，我们如何检索路由的 ID？

### 创建用于测试的路由器

请记住，在 Angular 中编写测试时，我们会手动配置许多被注入的类。路由（以及测试组件）有大量我们需要注入的依赖项。话虽如此，一旦配置完成，它就不是我们经常更改的东西，而且使用起来非常简单。

编写测试时，使用 beforeEach 配合 TestBed.configureTestingModule 来设置可注入的依赖项通常很方便。在测试我们的 ArtistComponent 时，我们将创建一个自定义函数来创建和配置用于测试的路由器：

```
code/routes/music/src/app/artist/artist.component.spec.ts

describe('ArtistComponent', () => {
    beforeEach(async(() => {
        configureMusicTests();
    }));
});
```

我们在辅助文件 MusicTestHelpers.ts 中定义 configureMusicTests。现在让我们看看它。

以下是 configureMusicTests 的实现。别担心，我们会逐部分解释：

```
code/routes/music/src/app/test/test.module.ts

export function configureMusicTests() {
  const mockSpotifyService: MockSpotifyService = new MockSpotifyService();

  TestBed.configureTestingModule({
    imports: [
      // TODO RouterTestingModule.withRoutes coming soon
      RouterTestingModule,
      TestModule
    ],
    providers: [
      mockSpotifyService.getProviders(),
      {
        provide: ActivatedRoute,
        useFactory: (r: Router) => r.routerState.root, deps: [Router]
      }
    ]
  });
}
```

我们首先创建一个 MockSpotifyService 的实例，我们将使用它来模拟 SpotifyService 的实际实现。

接下来，我们使用一个名为 TestBed 的类并调用 configureTestingModule。TestBed 是 Angular 自带的辅助库，用于简化测试。

在此示例中，TestBed.configureTestingModule 用于配置用于测试的 NgModule。您可以看到我们将一个 NgModule 配置作为参数提供，其中包含：

- imports 和
- providers

在我们的 imports 中，我们导入：

- RouterTestingModule，并使用我们的 routerConfig 对其进行配置——这会配置用于测试的路由
- TestModule —— 即声明我们将测试的所有组件的 NgModule（有关完整详细信息，请参阅 MusicTestHelpers.ts）

在 providers 中：

- 我们提供 MockSpotifyService（通过 mockSpotifyService.getProviders()）
- 以及 ActivatedRoute

让我们更仔细地看看这些，从 Router 开始。

#### Router

我们还没有讨论过的一件事是测试时我们想使用哪些路由。做这件事有很多不同的方法。首先，我们来看看这里在做什么：

```
code/routes/music/src/app/test/test.module.ts

32 @Component({
33   selector: 'blank-cmp',
34   template: ''
35 })
36 export class BlankCmp {
37 }
38
39 @Component({
40   selector: 'root-cmp',
41   template: '<router-outlet></router-outlet>'
42 })
43 export class RootCmp {
44 }
45
46 export const routerConfig: Routes = [
47   { path: '', component: BlankCmp },
48   { path: 'search', component: SearchComponent },
49   { path: 'artists/:id', component: ArtistComponent },
50   { path: 'tracks/:id', component: TrackComponent },
51   { path: 'albums/:id', component: AlbumComponent }
52 ];
```

在这里，对于空 URL，我们没有像在实际路由器配置中那样进行重定向，而是直接使用 BlankCmp。

当然，如果您想使用与顶层应用中相同的 RouterConfig，只需将其导出到某个位置并在此处导入即可。

如果您有一个更复杂的场景，需要测试大量不同的路由配置，您甚至可以向 musicTestProviders 函数接受一个参数，每次使用新的路由配置。

这里有很多可能性，您需要选择最适合您团队的方案。此配置适用于路由相对静态且一个配置适用于所有测试的情况。

现在我们拥有了所有依赖项，创建新的 Router 并在其上调用 r.initialNavigation()。

#### ActivatedRoute

ActivatedRoute 服务跟踪“当前路由”。它将 Router 本身作为依赖项，因此我们将其放在 deps 中并注入它。

#### MockSpotifyService

之前我们通过模拟支持它的 HTTP 库来测试我们的 SpotifyService。在这里，我们将模拟整个服务本身。让我们看看如何模拟此服务或任何服务。

#### 模拟依赖项

如果您查看 music/test 内部，会找到一个 mocks/spotify.ts 文件。让我们看看：

```
code/routes/music/src/app/test/spotify.service.mock.ts

import { SpyObject } from './test.helpers';
import { SpotifyService } from './../spotify_service';

export class MockSpotifyService extends SpyObject {
  getAlbumSpy;
  getArtistSpy;
  getTrackSpy;
  searchTrackSpy;
  mockObservable;
  fakeResponse;
}
```

在这里，我们声明 MockSpotifyService 类，它将是真实 SpotifyService 的模拟版本。这些实例变量将充当 *间谍*。

##### 间谍

间谍是一种特定的模拟对象类型，为我们提供两个好处：

- 1. 我们可以模拟返回值，以及
- 2. 统计方法被调用的次数以及使用了哪些参数。

为了在 Angular 中使用间谍，我们使用内部 SpyObject 类（Angular 用它来测试自身）。

您可以通过即时创建新的 SpyObject 来声明类，也可以让模拟类继承自 SpyObject，就像我们在代码中所做的那样。

继承或使用此类带来的好处是 spy 方法。spy 方法允许我们覆盖方法并强制返回值（以及观察并确保方法被调用）。我们在类构造函数中使用 spy：

```
code/routes/music/src/app/test/spotify.service.mock.ts

constructor() {
    super(SpotifyService);
    this.fakeResponse = null;
    this.getAlbumSpy = this.spy('getAlbum').and.returnValue(this);
    this.getArtistSpy = this.spy('getArtist').and.returnValue(this);
    this.getTrackSpy = this.spy('getTrack').and.returnValue(this);
    this.searchTrackSpy = this.spy('searchTrack').and.returnValue(this);
}
```

构造函数的第一行调用 SpyObject 构造函数，传递我们正在模拟的具体类。调用 super(...) 是可选的，但当您这样做时，模拟类将继承所有具体类方法，因此您可以覆盖正在测试的部分。

如果您好奇 SpyObject 的实现方式，可以在 angular/angular 仓库中查看，文件位于 /modules/angular2/src/testing/testing_internal.ts

调用 super 之后，我们正在初始化 fakeResponse 字段，稍后我们会将其设为 null。

接下来，我们声明将替换具体类方法的间谍。拥有对它们的引用在编写测试时设置预期和模拟响应会很有帮助。

当我们在 ArtistComponent 中使用 SpotifyService 时，实际的 getArtist 方法返回一个 Observable，而我们从组件中调用的方法是 subscribe 方法：
