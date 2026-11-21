```
code/nativescript/photos-near-me/app/services/geolocation.service.ts

31     public getDistanceFrom(latitude: number, longitude: number): string {
32         return humanizeDistance([{ latitude: latitude, longitude: longitude }, { latitude:
33         this.latitude, longitude: this.longitude }, 'en-US', 'us']);
34     }
```

The getDistanceFrom method will use the humanize-distance library to get us a better distance format like kilometers, miles, etc.

Like with the Flickr provider, the geolocation provider needs to be added the project's @NgModule block. Let's open our project's app/app.module.ts file and include the following lines:

```
1 import { GeolocationService } from "./services/geolocation.service";
2
3 @NgModule({
4     // ...
5     providers: [FlickrService, GeolocationService]
6 })
7 ...
```

Essentially, we're importing the provider and adding it to the providers array of the @NgModule block. At this point the geolocation provider can be used throughout the application.

# Including Mapbox Functionality in the NativeScript Application

As of right now neither of the two application routes have any functionality that is particularly useful. The application has two very useful providers, but they aren't being used yet.

Since geolocation will be used, it makes sense to present a map. There are many options when it comes to maps. Two popular map solutions are Mapbox and Google Maps. For this example Mapbox renders itself the most convenient.

To install Mapbox in a NativeScript application, execute the following: