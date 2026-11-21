

```
import { FlickrService } from "./services/flickr.service";

@NgModule({
  // ...
  providers: [FlickrService]
})
...
```

Flickr 提供程序现在可以在应用程序的各个页面中使用。

## 创建用于计算设备位置和距离的服务

到目前为止，所有 TypeScript 代码都与 Angular 通用，与 NativeScript 无关。此地理位置应用程序将依赖于 Android 或 iOS 设备的位置，因此必须使用 NativeScript 来原生接口与 GPS 组件交互。

由于 GPS 将在整个应用程序中使用，为其创建 Angular 提供程序是个好主意。这将保持代码整洁且易于维护。

在创建提供程序之前，必须将 JavaScript 库安装到项目中。

```
npm install humanize-distance --save
```

humanize-distance 库允许我们计算两个纬度和经度位置之间的距离。在检查用户设备位置与从 Flickr 返回的照片位置时，这将特别有用。

我们还需要使用 tns plugin 命令包含一个名为 nativescript-geolocation 的 NativeScript 库：

```
tns plugin add nativescript-geolocation
```

让我们创建另一个名为 geolocation.service 的服务：

touch app/services/geolocation.service.ts

在此新文件中，让我们包含以下基础代码：

```
import { Injectable } from "@angular/core";
import * as geolocation from "nativescript-geolocation";
var humanizeDistance = require("humanize-distance");

@Injectable()
export class GeolocationService {
  public latitude: number;
  public longitude: number;

  public getLocation(): Promise<any> { }

  public getDistanceFrom(latitude: number, longitude: number): string { }

  private _getCurrentLocation(): Promise<any> { }
}
```

此提供程序可注入到应用程序页面中。它将使用与原生 Android 和 iOS GPS 代码交互的 nativescript-geolocation 插件。humanize-distance 库的导入方式不同，因为它是 JavaScript 而非 TypeScript。

code/nativescript/photos-near-me/app/services/geolocation.service.ts

```
private _getCurrentLocation(): Promise<any> {
    return new Promise(
        (resolve, reject) => {
            geolocation.getCurrentLocation({
                desiredAccuracy: Accuracy.high,
                timeout: 20000
            })
            .then(location => {
                this.latitude = location.latitude;
                this.longitude = location.longitude;
                resolve();
            })
            .catch(error => {
              reject(error);
            })
        }
    );
}
```

使用地理位置插件，我们可以获取设备 GPS 的当前经度和纬度。这是一个异步请求，必须添加到 JavaScript Promise 或 Observable 中。_getCurrentLocation 的结果将是任何数据的 Promise。

并非所有设备都有 GPS 硬件，Android 和 iOS 都需要权限才能使用位置服务。因此，必须实施一些检查。

code/nativescript/photos-near-me/app/services/geolocation.service.ts

public getLocation(): Promise<any> {
    return new Promise(
        (resolve, reject) => {
            if (!geolocation.isEnabled()) {
                geolocation.enableLocationRequest(true).then(() => {
                    this._getCurrentLocation()
                        .then(resolve)
                        .catch(reject);
                });
            } else {
                this._getCurrentLocation()
                    .then(resolve)
                    .catch(reject);
            }
        });
    }
}
```

使用 getLocation 方法会检查地理位置服务是否已启用。如果未启用，将发出启用请求。只要一切检查通过，就会调用另一个 _getCurrentLocation 函数。如果地理位置服务已启用，也适用此情况。

拿到设备位置后，可以从不同位置（很可能是照片位置）计算距离。

code/nativescript/photos-near-me/app/services/geolocation.service.ts

31     public getDistanceFrom(latitude: number, longitude: number): string {
32         return humanizeDistance([{ latitude: latitude, longitude: longitude }, { latitude:
33         this.latitude, longitude: this.longitude }, 'en-US', 'us']);
34     }
```

getDistanceFrom 方法将使用 humanize-distance 库来获取更好的距离格式，例如千米、英里等。

与 Flickr 提供程序一样，地理位置提供程序需要添加到项目的 @NgModule 块中。让我们打开项目的 app/app.module.ts 文件并包含以下行：

```
1 import { GeolocationService } from "./services/geolocation.service";
2
3 @NgModule({
4     // ...
5     providers: [FlickrService, GeolocationService]
6 })
7 ...
```

基本上，我们正在导入提供程序并将其添加到 @NgModule 块的 providers 数组中。此时，地理位置提供程序可以在整个应用程序中使用。

## 在 NativeScript 应用程序中包含 Mapbox 功能

目前，两个应用程序路由都没有特别有用的功能。应用程序有两个非常有用的提供程序，但它们尚未被使用。

由于将使用地理位置，因此显示地图是合理的。在地图方面有许多选择。两个流行的地图解决方案是 Mapbox 和 Google Maps。对于此示例，Mapbox 显得最方便。

要在 NativeScript 应用程序中安装 Mapbox，请执行以下操作：

```
tns plugin add nativescript-mapbox
```

NativeScript 的 Mapbox 插件有自己的一组可用 HTML 标记标签。要在 Angular 应用程序中公开这些标签，必须在项目的 app/app.module.ts 文件中注册它们，如下所示：

```
import { registerElement } from "nativescript-angular/element-registry";
var map = require("nativescript-mapbox");
registerElement("Mapbox", () => map.Mapbox);
```

注册后，<Mapbox> 标签可以在 HTML 文件中使用。但是，Mapbox 需要有效的 API 令牌才能使用。

通过 Mapbox 开发者页面 162 注册 API 令牌。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_738_0.png)

让我们将 mapbox access_token 的值存储到项目的 app/config.js 文件中。这是我们添加 Flickr API 信息的同一文件。修改此文件以使其如下所示：

```
export const Config = {
    Flickr: {
        CLIENT_ID: "FLICKR_CLIENT_ID_HERE",
        API_URL: "https://api.flickr.com/services/rest/"
    },
    MapBox: {
        ACCESS_TOKEN: "MAPBOX_ACCESS_TOKEN_HERE"
    }
};
```

Mapbox API 令牌将以类似于在应用程序中获取 Flickr API 令牌的方式获得。虽然 Mapbox 尚未添加到 UI 或页面逻辑中，但现在可以添加了。

## 实现地理位置应用程序的第一个页面

到目前为止，这个项目进行了大量准备工作，但每个页面现在都已准备好制作。

打开先前创建的 app/components/imageList-component/imageList.component.ts 文件。我们添加了基础，但现在是时候用功能逻辑完成它了。

```
import { Component, NgZone } from "@angular/core";
import { FlickrService } from "./../services/flickr.service";
import { PhotosSearchResponse } from "../../models/photosSearchResponse";
import { Router } from "@angular/router";
import { GeolocationService } from "./../services/geolocation.service";
import { Config } from "./../app.config";

@Component({
    selector: "ImagesListComponent",
    templateUrl: "components/images-list-component/images-list.component.html"
})
export class ImagesListComponent {
    private mapbox: any;
    public mapboxKey: string;
    public photos: PhotosSearchResponse[];
}
```

