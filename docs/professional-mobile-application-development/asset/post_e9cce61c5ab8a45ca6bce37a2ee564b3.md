
```
- (void)prepareForSegue:(UIStoryboardSegue *)segue sender:(id)sender
{
    if ([segue.identifier isEqualToString:@"Details"])
    {
        DetailViewController *detailView = segue.destinationViewController;
        UITableViewCell *dataCell = (UITableViewCell *)sender;
        [detailView setData:dataCell.textLabel.text];
    }
}
```

After all of the code has been added to the new View Controllers you created, you need to go back to the Storyboard and attach them as shown in Figure 7-41. You do this using the Identity Inspector found near the upper right of the screen when you are viewing the storyboard. Map each view to the correct class that was created.

With this logic in place, you should now have a working Derby App created natively with iOS. Your app should look similar to Figure 7-42.

![](img/a2ee65fa12dec630c30eee1873b57f84_251_0.png)

FIGURE 7-41: Attaching a class to a View

![](img/a2ee65fa12dec630c30eee1873b57f84_251_1.png)

FIGURE 7-42: Completed Derby application

This section of the iOS chapter covered creating a native iOS mobile app using Xcode and Objective-C. The Derby app example covers the major functionality that a mobile developer would encounter when creating an app, such as creating UI and communicating with an external data service. By no means does this section give complete coverage as to what it takes to be an iOS developer, but it should lead you in the right direction.

## OTHER USEFUL IOS THINGS

The two example projects up to this point have provided the basics for creating iOS applications that will go out to a web service and render the collected data on the screen. By no means do we feel that we have covered every possible situation you may need to develop a solution for, so we wanted to finish this chapter by providing a few more short examples that will help you out when discovering how the iOS framework works.

## Offline Storage

Even if your application is using a web service for retrieving information, at some point you may need to save information on the device. Depending on the size and type of data, you have a few different options.

## Plist

Property lists are the simplest way to store information on the device. In the Mac world, many applications use the plist format to store application settings, information about the application, and even serialized objects. It's best to keep the data contained in these files simple and small, though.

The following example finds the path to a plist stored in the supporting files directory, with a name of example. It then loads the plist into a dictionary object, and loops through each time writing the contents of each item in the plist to the debug console.

```
- (void)getValuesFromPlist
{
    // build the path to your plist
    NSString *path = [[NSBundle mainBundle] pathForResource:
    @"example" ofType:@"plist"];

    // load the plist into a dictionary
    NSDictionary *plistData = [[NSDictionary alloc] initWithContentsOfFile:path];

    // loop through each of the Items in the property list and log
    // (NSString *)item in plistData
    NSLog(@"Value=%@", item);
}
```

If you want to get a single item out of the plist the code is very similar. The following example creates a function named outputSinglePlistValue that takes in the name of the item you want to output, itemName. You then just use the objectForKey method to get the value of a specific key in the dictionary that was returned.

```
- (void)outputSinglePlistValue: (NSString*) itemName
{
    // build the path to your plist
    NSString *path = [[NSBundle mainBundle] pathForResource:
    @"example" ofType:@"plist"];

    // load the plist into a dictionary
    NSDictionary *plistData = [[NSDictionary alloc] initWithContentsOfFile:path];

    NSString *value = [plistData objectForKey:itemName];

    NSLog(@"Name=%@-Value=%@", itemName,value);
}
```

To write to the plist file, again you need to load the plist into a dictionary, this time a mutable dictionary that will allow you to make changes. You can use the setValue method to change the value of a key, and then write the plist database to a file named example.

```
- (void)writeToPlist
{
    NSString *path = [[NSBundle mainBundle] pathForResource:
    @"example" ofType:@"plist"];

    NSMutableDictionary *plistData = [[NSMutableDictionary alloc]
    initWithContentsOfFile:path];

    [plistData setValue:@"Modified Value" forKey:@"Test1"];
    [plistData writeToFile:path atomically: YES];
}
```

## Core Data

If the data that you need to persist on the device is nontrivial, meaning there is a great deal of it or its complex, Core Data is the way to go. Core Data is described by Apple as a “schema-driven object graph management and persistence framework.” Core Data is not an ORM (Object Relational Mapper). Core Data is an API that abstracts the actual data store of the objects. Core Data can be configured to store these objects as a SQLite database, a plist, custom data, or a binary file. Core Data has a steep learning curve, but is well worth learning more about if your app will have a great deal of data held within.

## GPS

One of the great benefits to mobile devices is the GPS functionality. Once you are able to get over the hurdles of learning the basic functions within the iOS platform, starting to work with the GPS functions can be a great deal of fun.

The GPS functions are located in the CoreLocation framework, which is not added to a new project by default. To do this, you will need to click the Build Phases tab on the project settings page as shown in Figure 7-43.

![](img/a2ee65fa12dec630c30eee1873b57f84_254_0.png)

FIGURE 7-43 Build Phases tab

Once on the Build Phases tab, expand the Link Binary With Libraries section, and click the + button. You are then prompted with a list of frameworks to add. Select the CoreLocation.framework as shown in Figure 7-44.

![](img/a2ee65fa12dec630c30eee1873b57f84_254_1.png)

FIGURE 7-44: Adding the CoreLocation framework

With the reference to the CoreLocation framework in place, you are now ready to start working with the GPS functionality. Start with the ViewController.h file. The CLLocationManager class will send out updates anytime the location is changed. These updates are sent out using the delegate pattern, which simply means your view controller needs to implement the CLLocationManagerDelegate protocol.

```
@interface ViewController : UIViewController
<CLLocationManagerDelegate>
CLLocationManager *locationManager;
}
```

Once your header file implements the correct delegate, you can initialize the location manager in the ViewDidLoad method of the ViewController.h file. When you initialize this class, you have control over how frequently you want to receive updates as well as how accurately you want them.

```
// GPS Example
locationManager = [[CLLocationManager alloc] init];
locationManager.delegate = self;
locationManager.distanceFilter = kCLDistanceFilterNone;
// get GPS Data with best accuracy
locationManager.desiredAccuracy = kCLLocationAccuracyBest;
[locationManager startUpdatingLocation];
```

The last step you need to perform is to implement the method that is called whenever the location has changed. In this method you convert the raw GPS data that is sent from iOS to the common format of Degrees, Minutes, and Seconds, and then log the latitude and longitude:

```
- (void)locationManager:(CLLocationManager *)manager
didUpdateToLocation:(CLLocation *)newLocation
fromLocation:(CLLocation *)oldLocation
{
// turn the raw lat info into degrees, minutes, seconds
int latDegrees = newLocation.coordinate.latitude;
double latDecimal = fabs(newLocation.coordinate.latitude - latDegrees);
int latMinutes = latDecimal * 60;
double latSeconds = latDecimal * 3600 - latMinutes * 60;

NSString *latitude = [NSString stringWithFormat:@"%d° %d' %.1f\"", latDegrees,
latMinutes, latSeconds];
NSLog(latitude);

// turn the raw long into degrees, minutes, seconds
int longDegrees = newLocation.coordinate.longitude;
double longDecimal = fabs(newLocation.coordinate.longitude - longDegrees);
int longMinutes = longDecimal * 60;
double longSeconds = longDecimal * 3600 - longMinutes * 60;
NSString *longitude = [NSString stringWithFormat:@"%d° %d' %.1f\"", longDegrees,
longMinutes, longSeconds];
NSLog(longitude);
}
```
