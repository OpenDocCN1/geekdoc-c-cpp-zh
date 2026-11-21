```
import { FlickrService } from "./services/flickr.service";

@NgModule({
  // ...
  providers: [FlickrService]
})
...
```

The Flickr provider can now be used in the various pages of the application.

# Creating a Service for Calculating Device Location and Distance

Up until now, all the TypeScript has been general to Angular and with nothing to do with NativeScript. This geolocation application will have dependence on the location of the Android or iOS device so NativeScript must be used to natively interface with the GPS components.

Because GPS will be used throughout the application, it is a good idea to create an Angular provider for it. This will keep the code clean and maintainable.

Before creating the provider, a JavaScript library must be installed into the project.

```
npm install humanize-distance --save
```

The humanize-distance library allows us to calculate the distance between two latitude and longitude locations. This will be particularly useful when checking our user's device location versus that of a photo returned from Flickr.

We'll also need to include a nativescript library called nativescript-geolocation using the tns plugin command:

```
tns plugin add nativescript-geolocation
```

Let's create another service called the geolocation.service: