```
lat: this.geolocationService.latitude,
lng: this.geolocationService.longitude,
animated: true
}),
error => console.log(error)));
});
}
```

Once triggered, the mapbox variable will be set with the current Mapbox. Using the geolocation service, the device GPS location is obtained and Flickr photos near the location are queried. A humanized distance is calculated for each of the photos retrieved from the API call.

The photos obtained from the Flickr API are stored in the photos array at which point they are placed as markers on the map using the dropMarkers method. At the end of the initialization period the map is centered on the devices location.

The dropMarkers method called from the onMapReady looks like the following:

```
code/nativescript/photos-near-me/app/components/imagesList-component/imagesList.component.ts
public dropMarkers() {
    let markers = this.photos.map((photo: PhotosSearchResponse, index: number) => {
        return {
            lat: photo.latitude,
            lng: photo.longitude,
            onTap: () => {
                this.zone.run(() => {
                    this.showPhoto({ index: index });
                });
            }
        });
    });
    this.mapbox.addMarkers(markers);
}
```

In the above method, the photos array is recreated through a JavaScript map and stored as markers. The new objects found in the array include the longitude and latitude of the photo and a tap event, showPhoto, which will navigate to the next