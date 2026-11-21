```
code/nativescript/photos-near-me/app/services/flickr.service.ts

public photoSearch(lat: number, lon: number): Observable<PhotoSearchResponse[]> {
    let url = `${Config.Flickr.API_URL}method=flickr.photos.search&api_key=${Config.Flickr.CLIENT_ID}&content_type=1&lat=${lat}&lon=${lon}&extras=url_q,geo&format=json&nojsoncallback=1`;
    return this.http.get(url)
        .map(response => response.json().photos.photo)
        .catch(error => Observable.throw(error));
}
```

An HTTP request is made per the Flickr API documentation. Using RxJS, the response of the request is transformed using the `map` operator to be of type `PhotoSearchResponse`. If there is an error in the response, it will be caught through the normal http promise error chain. Just like normal Angular, our HTTP request won't execute until the observable is subscribed.

The `getPhotoInfo` method will take a photo id, probably from the result returned in the previous `photoSearch` function:

```
code/nativescript/photos-near-me/app/services/flickr.service.ts

public getPhotoInfo(photoId: number): Observable<GetInfoResponse> {
    let url = `${Config.Flickr.API_URL}method=flickr.photos.getInfo&api_key=${Config.Flickr.CLIENT_ID}&photo_id=${photoId}&format=json&nojsoncallback=1`;
    return this.http.get(url)
        .map(response => response.json().photo)
        .catch(error => Observable.throw(error));
}
```

Like with the `photosSearch` function, the `getPhotoInfo` function makes a HTTP request against the Flickr API and parse the response using RxJS.

Before the Flickr provider can be used throughout the application, it must be added to the `@NgModule` block similarly to how the application pages were added.

Inside the project's `app/app.module.ts` file, we need to import the Flickr service must be imported and then add it to the `providers` array in the `@NgModule` block: