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

The Mapbox API token will be obtained similarly to how the Flickr API token was obtained within the application. While Mapbox hasn't been added to the UI or the page logic, it is not able to be added.

# Implementing the First Page of the Geolocation Application

There was a lot of preparation that went into this project so far, but each of the pages are now ready to be crafted.

Open the app/components/imageList-component/imageList.component.ts file that was created earlier. We added foundation, but now it is time to finish it with functional logic.

```
import { Component, NgZone } from "@angular/core";
import { FlickrService } from "./../services/flickr.service";
import { PhotosSearchResponse } from "../../models/photosSearchResponse";
import { Router } from "angular/router";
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