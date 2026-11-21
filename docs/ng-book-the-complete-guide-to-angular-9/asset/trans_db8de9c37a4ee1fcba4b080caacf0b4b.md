

- 4. 再次前进
- 5. 返回新的根组件。

当我们想要测试依赖于路由的组件时，这会是我们经常要做的事情，因此随身携带这个辅助函数非常方便。

请注意，我们再次使用 TestBed 库来调用 TestBed.createComponent。此函数会创建适当类型的组件。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_626_0.png)

RootCmp 是我们在 MusicTestHelpers 中创建的一个空组件。你绝对不需要为根组件创建一个空组件，但我喜欢这样做，因为它让我们可以大致隔离地测试子组件（ArtistComponent）。也就是说，我们不必担心父应用组件的影响。

话虽如此，也许你想确保子组件在上下文中正确运行。在这种情况下，你可能希望使用应用的普通父组件，而不是使用 RootCmp。

接下来，我们使用 router 导航到 URL /artists/2 并前进。当我们导航到该 URL 时，ArtistComponent 应该被初始化，因此我们断言 SpotifyService 的 getArtist 方法已使用正确的值被调用。

## 测试 ArtistComponent 方法

请记住，ArtistComponent 有一个调用 back() 函数的 href。

```
code/routes/music/src/app/artist/artist.component.ts

back(): void {
  this.location.back();
}
```

让我们测试当调用 back 方法时，router 会将用户重定向到上一个位置。

当前位置状态由 Location 服务控制。当我们需要将用户发送回上一个位置时，我们使用 Location 的 back 方法。

以下是我们测试 back 方法的方式：

```
code/routes/music/src/app/artist/artist.component.spec.ts
40 describe('back', () => {
41   it('returns to the previous location', fakeAsync(
42     inject([Router, Location],
43       (router: Router, location: Location) => {
44         const fixture = createRoot(Router, RootCmp);
45         expect(location.path()).toEqual('/');
46
47         router.navigateByUrl('/artists/2');
48         advance(fixture);
49         expect(location.path()).toEqual('/artists/2');
50
51         const artist = fixture.debugElement.children[1].componentInstance;
52         artist.back();
53         advance(fixture);
54
55         expect(location.path()).toEqual('/');
56       })));
57   });
```

初始结构类似：我们注入依赖项并创建一个新组件。

我们有一个新的期望 - 我们断言 `location.path()` 等于我们预期的值。

我们还有一个新想法：我们正在访问 `ArtistComponent` 本身的方法。我们通过行 `fixture.debugElement.children[1].componentInstance` 获取对 `ArtistComponent` 实例的引用。

现在我们有了组件的实例，就可以直接在其上调用方法，例如 `back()`。

调用 `back()` 后，我们前进，然后验证 `location.path()` 是我们预期的值。

## 测试 ArtistComponent DOM 模板值

我们需要在 `ArtistComponent` 上测试的最后一件事是渲染艺术家的模板。

```
code/routes/music/src/app/artist/artist.component.html

<div *ngIf="artist">
  <h1>{{ artist.name }}</h1>

  <p>
    <img src="{{ artist.images[0].url }}"/>
  </p>

  <p><a href (click)="back()">Back</a></p>
</div>
```

请记住，实例变量 artist 由 SpotifyService getArtist 调用的结果设置。由于我们使用 MockSpotifyService 模拟 SpotifyService，模板中应有的数据应为 mockSpotifyService 返回的内容。让我们看看如何做到这一点：

```
code/routes/music/src/app/artist/artist.component.spec.ts

describe('renderArtist', () => {
  it('renders album info', fakeAsync(
    inject([Router, SpotifyService],
      (router: Router, mockSpotifyService: MockSpotifyService) => {
        const fixture = createComponent(Router, RootCmp);

        const artist = {name: 'ARTIST NAME', images: [{url: 'IMAGE_1'}]};
        mockSpotifyService.setResponse(artist);

        router.navigateByUrl('/artists/2');
        advance(fixture);

        const compiled = fixture.debugElement.nativeElement;

        expect(compiled.querySelector('h1').innerHTML).toContain('ARTIST NAME');
        expect(compiled.querySelector('img').src).toContain('IMAGE_1');
      }
    ));
});
```

这里新的一点是，我们正在使用 setResponse 手动设置 mockSpotifyService 的响应。

artist 变量是一个 *测试夹具*，代表我们在调用 Spotify API 的 artists 端点 GET `https://api.spotify.com/v1/artists/{id}` 时获得的内容。

真实 JSON 的样子如下：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_629_0.png)

Postman - Spotify 获取艺术家端点

但是，对于这个测试，我们只需要 name 和 images 属性。

当我们调用 setResponse 方法时，该响应将用于我们对任何服务方法进行的下一次调用。在此示例中，我们希望 getArtist 方法返回此响应。

接下来，我们使用 router 导航并前进。现在视图已渲染，我们可以使用组件视图的 DOM 表示来检查艺术家是否已正确渲染。

我们通过获取 `DebugElement` 的 `nativeElement` 属性来做到这一点，即使用行 `fixture.debugElement.nativeElement`。

在我们的断言中，我们期望看到包含艺术家名称的 H1 标签，在本例中为字符串 ARTIST NAME（因为上面的 artist fixture）。

要检查这些条件，我们使用 `nativeElement` 的 `querySelector` 方法。该方法将返回与提供的 CSS 选择器匹配的第一个元素。

对于 H1，我们检查文本确实是 `ARTIST NAME`，对于图像，我们检查其 `src` 属性是 `IMAGE 1`。

至此，我们完成了对 `ArtistComponent` 类的测试。

## 测试表单

要编写表单测试，让我们使用在表单章节中创建的 `DemoFormWithEventsComponent` 组件。这个示例是一个很好的候选，因为它使用了 Angular 表单的几个功能：

- 它使用 FormBuilder
- 具有验证
- 处理事件

作为提醒，以下是该类的完整代码：

## code/forms/src/app/demo-form-with-events/demo-form-with-events.component.ts

```
import { Component, OnInit } from '@angular/core';
import {
  FormBuilder,
  FormGroup,
  Validators,
  AbstractControl
} from '@angular/forms';

@Component({
  selector: 'app-demo-form-with-events',
  templateUrl: './demo-form-with-events.component.html',
  styles: []
})
export class DemoFormWithEventsComponent implements OnInit {
  myForm: FormGroup;
  sku: AbstractControl;

  ngOnInit() {

  }

  constructor(fb: FormBuilder) {
    this.myForm = fb.group({
      'sku': ['', Validators.required]
    });

    this.sku = this.myForm.controls['sku'];

    this.sku.valueChanges.subscribe(
      (value: string) => {
        console.log('sku changed to:', value);
      }
    );

    this.myForm.valueChanges.subscribe(
      (form: any) => {
        console.log('form changed to:', form);
      }
    );
  }

  onSubmit(form: any): void {
    console.log('you submitted value:', form.sku);
}
}
```

以及模板：

```
code/forms/src/app/demo-form-with-events/demo-form-with-events.component.html

<div class="ui raised segment">
  <h2 class="ui header">Demo Form: with events</h2>
  <form [formGroup]="myForm"
    (ngSubmit)="onSubmit(myForm.value)"
    class="ui form">

    <div class="field"
      [class.error]="!sku.valid && sku.touched">
      <label for="skuInput">SKU</label>
      <input type="text"
        class="form-control"
        id="skuInput"
        placeholder="SKU"
        [formControl]="sku">
      <div *ngIf="sku.valid"
        class="ui error message">SKU is invalid</div>
      <div *ngIf="sku.hasError('required')"
        class="ui error message">SKU is required</div>
    </div>

    <div *ngIf="!myForm.valid"
      class="ui error message">Form is invalid</div>

    <button type="submit" class="ui button">Submit</button>
  </form>
</div>
```

简单回顾一下，这段代码将具有以下行为：

- 当 SKU 字段没有值时，将显示两个验证错误：SKU 无效 和 SKU 是必填项
- 当 SKU 字段的值更改时，我们会向控制台记录一条消息

