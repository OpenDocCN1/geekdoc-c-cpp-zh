

```typescript
import { ImagesListComponent } from "./components/images-list-component/images.list.component";
import { ImageComponent } from "./components/image-component/image.component";
export const routes = [
  { path: "", component: ImagesListComponent },
  { path: "image-component/:photoId", component: ImageComponent },
];
export const navigatableComponents = [
  ImagesListComponent,
  ImageComponent
];
```

在上述代码中，ImagesListComponent 和 ImageComponent 类都已被导入。routes 定义了如何导航到每个类以及可以传递什么数据。ImagesListComponent 具有一个空路径，它表示应用程序启动时加载的默认或第一个页面。ImageComponent 具有一个带有一个 URL 参数的路径，该参数表示可以从 ImagesListComponent 页面传递到 ImageComponent 页面的数据片段。

不妨先不急于深入，photo_id 表示我们希望在第二个页面加载的照片。这是 Flickr API 的一部分。

app/app.routing.ts 文件需要被导入并添加到项目的 @NgModule 块中。在我们项目的 app/app.module.ts 文件中，包含以下 TypeScript 代码：

```typescript
import { NativeScriptModule } from "nativescript-angular/platform";
import { NgModule } from "@angular/core";
import { NativeScriptFormsModule } from "nativescript-angular/forms";
import { NativeScriptHttpModule } from "nativescript-angular/http";
import { NativeScriptRouterModule } from "nativescript-angular/router";
import { registerElement } from "nativescript-angular/element-registry";
import { AppComponent } from "./app.component";
import { routes, navigatableComponents } from "./app.routing";
@NgModule({
  imports: [
    NativeScriptModule,
    NativeScriptFormsModule,
    NativeScriptHttpModule,
    NativeScriptRouterModule,
    NativeScriptRouterModule.forRoot(routes)
  ],
  declarations: [
    AppComponent,
    ...navigatableComponents,
  ],
  bootstrap: [AppComponent],
  providers: []
}
export class AppModule {}
```

此文件中的设置比默认情况下更多。为了节省时间，我们导入了 NativeScriptFormsModule、NativeScriptHttpModule 和 NativeScriptRouterModule，以及在前一个文件中定义的 routes 和 navigatableComponents 变量。

每个模块都被添加到 @NgModule 块的 imports 数组中，而 navigatableComponents 变量中找到的两个页面类被添加到 declarations 数组中。

尽管应用程序目前功能不多，但它已经连接在一起并准备就绪。添加 UI 组件和功能将在后面探讨。

最后，我们需要通过 routes 为页面添加一个渲染位置。在我们的主应用组件 app/app.component.html 中，让我们添加 <page-router-outlet/> 标记来告诉 Angular 在哪里渲染子路由。由于视图之间没有任何共享视图，可以用此标记替换所有内容：

```
<page-router-outlet></page-router-outlet>
```

## 创建用于获取照片和数据的 Flickr 服务

Flickr 将是此应用程序的关键部分。与其在每个希望使用它的页面中直接调用 Flickr API，不如创建一个 Angular 服务（也称为提供程序）的方法更好。

在 Flickr 提供程序中，我们可以添加逻辑来根据纬度和经度信息查询照片，以及获取特定照片的信息。

在设计此提供程序之前，最好为应用程序创建一个全局配置文件。这将防止应用程序中出现硬编码的 URL 值等问题。

让我们创建一个 app/config.ts 文件并包含以下内容：

```
export const Config = {
  Flickr: {
    CLIENT_ID: "FLICKR_CLIENT_ID_HERE",
    API_URL: "https://api.flickr.com/services/rest/?"
  }
};
```

在使用 Flickr API 之前，需要创建一个帐户以获取客户端 ID。我们将前往 https://www.flickr.com/services/api/161 并创建一个帐户。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_729_0.png)

Flickr 将创建一个特定于我们应用程序的 `client_id`。这是我们 `app/config.ts` 文件中 `FLICKR_CLIENT_ID_HERE` 的值。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_730_0.png)

创建配置文件后，我们需要为 Flickr 响应定义一个数据模型。虽然这并非绝对必要，但它确实能创建一个更易于维护的 TypeScript 应用程序。

让我们创建 `app/models` 目录（如果尚不存在）：

```
mkdir app/models
```

创建一个 `app/models/getInfoResponse.ts` 文件并包含以下 TypeScript 代码：

```
code/nativescript/photos-near-me/app/models/getInfoResponse.ts
interface Owner {
    username: string;
    realname: string;
}

export class GetInfoResponse {
    owner: Owner;
    farm: number;
    server: number;
    secret: string;
    id: number;
    url: string;
}
```

以上表示从 Flickr flickr.photos.getInfo RESTful 端点返回的数据。这些数据使得可以获取图像文件，同时持有有关该图像文件的信息。

我们需要的第二个模型是用于 Flickr 搜索数据。创建一个 app/models/photosSearchResponse.ts 文件，包含以下 TypeScript 代码：

```
code/nativescript/photos-near-me/app/models/photosSearchResponse.ts
export class PhotosSearchResponse {
    id: string;
    owner: string;
    secret: string;
    server: number;
    title: string;
    latitude: string;
    longitude: string;
    datetaken: string;
    url_t: string;
    url_m: string;
    url_l: string;
    url_n: string;
    distance: string;

    constructor() {
        this.url_n = "";
    }
}
```

上述模型包含有用信息，例如照片 ID、所有者和地理位置信息，这些在发现图像并在应用程序第二个页面上显示它们时都很有用。

创建数据模型后，我们现在可以创建 Flickr 服务了。让我们在项目中创建 app/services/flickr.service.ts 文件。

```
mkdir app/services
touch app/services/flickr.service.ts
```

我们将从 flickr.service.ts 文件中的这个基础开始：

```typescript
import { Component, Injectable } from "@angular/core";
import { Http, Response } from "@angular/http";
import { Observable } from "rxjs/Rx";
import { Config } from "../app.config";
import { PhotosSearchResponse } from "../models/photosSearchResponse";
import { GetInfoResponse } from "../models/getInfoResponse";
import 'rxjs/add/operator/map';

@Injectable()
export class FlickrService {
    public constructor(private http: Http) { }

    public photosSearch(lat: number, lon: number): Observable<PhotosSearchResponse[]> { }

    public getPhotoInfo(photoid: number): Observable<GetInfoResponse> { }
}
```

photosSearch 和 getPhotoInfo 函数都返回可观察对象，即通过向 Flickr API 发出 HTTP 请求获得的数据流。

photosSearch 函数将接受纬度和经度，并将其应用于 Flickr API，如下所示：

```
code/nativescript/photos-near-me/app/services/flickr.service.ts

public photosSearch(lat: number, lon: number): Observable<PhotosSearchResponse[]> {
    let url = `${Config.Flickr.API_URL}method=flickr.photos.search&api_key=${Config.Flickr.CLIENT_ID}&content_type=1&lat=${lat}&lon=${lon}&extras=url_q,geo&format=json&nojsoncallback=1`;
    return this.http.get(url)
        .map(response => response.json().photos.photo)
        .catch(error => Observable.throw(error));
}
```

根据 Flickr API 文档发出 HTTP 请求。使用 RxJS，请求的响应使用 `map` 运算符转换为 `PhotoSearchResponse` 类型。如果响应中存在错误，它将通过正常的 HTTP Promise 错误链捕获。与普通 Angular 一样，我们的 HTTP 请求在可观察对象被订阅之前不会执行。

`getPhotoInfo` 方法将接受一个照片 ID，可能来自之前 `photoSearch` 函数返回的结果：

```
code/nativescript/photos-near-me/app/services/flickr.service.ts

public getPhotoInfo(photoId: number): Observable<GetInfoResponse> {
    let url = `${Config.Flickr.API_URL}method=flickr.photos.getInfo&api_key=${Config.Flickr.CLIENT_ID}&photo_id=${photoId}&format=json&nojsoncallback=1`;
    return this.http.get(url)
        .map(response => response.json().photo)
        .catch(error => Observable.throw(error));
}
```

与 `photosSearch` 函数一样，`getPhotoInfo` 函数针对 Flickr API 发出 HTTP 请求，并使用 RxJS 解析响应。

在 Flickr 提供程序可以在整个应用程序中使用之前，必须将其添加到 `@NgModule` 块中，方式与添加应用程序页面类似。

在项目的 `app/app.module.ts` 文件中，我们需要导入 Flickr 服务，然后将其添加到 `@NgModule` 块的 `providers` 数组中：

