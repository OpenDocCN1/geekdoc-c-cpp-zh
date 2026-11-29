# Get This Recipe's Code

To find this recipe's full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 8.

# Recipe: Recording Video

Even in the age of ubiquitous cameras on iOS 7, exercise caution regarding not just the availability but also the kinds of cameras provided by each device. When recording video, your application should check whether a device supports camera-based video recording.

This is a two-step process. It isn’t sufficient to only check for a camera, such as those in the first-generation and 3G iPhones (in contrast to early iPad and iPod touch models, which shipped without cameras). Only the 3GS and newer units provided video-recording capabilities and, however unlikely, future models could ship without cameras or with still cameras.

That means you perform two checks: first, that a camera is available, and second, that the available capture types include video. This method returns a Boolean value indicating whether the device running the application is video-ready:

```
-(BOOL)videoRecordingIsAvailable
{
    // The source type must be available
    if (![UIImagePickerController isSourceTypeAvailable:
        UIImagePickerControllerSourceTypeCamera])
        return NO;

    // And the media type must include the movie type
    NSArray *mediaTypes = [UIImagePickerController
        availableMediaTypesForSourceType:
        UIImagePickerControllerSourceTypeCamera]
    return [mediaTypes containsObject:(NSString *)kUTTypeMovie];
}
```

This method searches for a movie type (kUTTypeMovie, aka public.movie) in the results for the available media types query. Uniform Type Identifiers (UTIs) are strings that identify abstract types for common file formats such as images, movies, and data. UTIs are discussed in further detail in Chapter 11, “Documents and Data Sharing.” These types are defined in the Mobile Core Services module. Be sure to import the module in your source file:

```
@import MobileCoreServices;
```

# Creating the Video-Recording Picker

Recording video is almost identical to capturing still images with the camera. Recipe 8-3 allocates and initializes a new image picker, sets its delegate, and presents it: