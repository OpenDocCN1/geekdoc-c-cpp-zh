touch app/services/geolocation.service.ts

In this new file, let's include the following foundation code:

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

This provider will be injectable into the application pages. It will use the nativescript-geolocation plugin which interfaces with native Android and iOS GPS code. The humanize-distance library is imported differently because it is JavaScript rather than TypeScript.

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
            });
        }
    );
}
```