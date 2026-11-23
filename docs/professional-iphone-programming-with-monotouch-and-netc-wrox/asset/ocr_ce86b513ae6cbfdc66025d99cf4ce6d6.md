The annotation (or callout) is added by the call to Map.AddAnnotationObject(). Map.GetViewForAnnotation usually gets called soon after — it is executed every time an annotation becomes visible on the map in order for the relevant View object to be fetched so that the annotation can be placed within it. Here are some important features of the GetViewForAnnotation method to review:

+   - Line 1 returns immediately if the annotation parameter is of type MKUserLocation. This is because the method is called for every annotation added to the map, including the Current Location marker, which you do not want to customize.
+   - Line 2 casts the annotation parameter to a subclass of MKAnnotation. This is important because the type of the parameter is NSObject, which does not allow you to access any of the MKAnnotation properties required to customize the pin.
+   - Line 3 creates a new instance of MKPinAnnotationView passing the MyAnnotation class to provide the callout text and location information. The second parameter "mypin" is for re-using objects to save memory, which is discussed in more detail later in the chapter.
+   - AnimatesDrop determines whether the pin “drops” from the top of the screen onto the map, or just appears in place.
+   - CanShowCallout determines whether a callout appears when the pin is touched. If this is false the callout won’t appear, even if it has been created.
+   - Line 8 returns MKPinAnnotationView to be added to the MKMapView.

The finished application in Figure 7-13 shows an annotation with its callout displayed.

![](bbox=[0.66, 0.41, 0.93, 0.55])

# FIGURE 7-13

> > Objective-C doesn’t have the same event concept that .NET does, which is why the iPhone SDK uses the delegate class pattern to provide a mechanism to “call back” into your code. The delegate pattern has been used a number of times in this chapter for CoreLocation functionality.
> > Early versions of MonoTouch also required MKMapKit to use a subclass of MKMapViewDelegate to handle methods like GetViewForAnnotation and RegionDidChange; however, this pattern is unfamiliar to C# programmers. The MonoTouch team is gradually making the Objective-C APIs more .NET-like by exposing .NET events and properties in place of the delegate classes.
> > The result is the GetViewForAnnotation delegate in this example — much easier to use because no additional classes are required. The MKMapView.Delegate = MKMapViewDelegate subclass approach still works, but offers no advantage over the neater C# syntax.
> > Over time it is likely that other areas of the iPhone SDK that use delegates will be similarly “improved” in MonoTouch by the addition of C# events.