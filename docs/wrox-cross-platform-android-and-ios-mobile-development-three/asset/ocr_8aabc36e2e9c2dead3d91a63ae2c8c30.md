the same way as table cells are re-used by UITableView in Chapter 6; and similar to virtualized list controls in Windows Presentation Foundation).

The updated GetViewForAnnotation code in Listing 7-9 shows how this works.

```
LISTING 7-9: Reusable annotations in GetViewForAnnotation (Mapping05/Main.cs)

Map.GetViewForAnnotation = delegate
    (MKMapView mapView, NSObject annotation)
    {
    if (annotation is MKUserLocation) return null;     // line 1
    MyAnnotation ma = annotation as MyAnnotation;      // line 2
    var pinView=mapView.DequeueReusableAnnotation("mypin"); // line 3
    if (pinView == null)                               // line 4
    { // new object with same identifier, passing in the annotation
    pinView = new MKPinAnnotationView(ma, "mypin");    // line 5
    }
    else
    { // re-use MKPinAnnotationView with 'mypin' identifier
    pinView.Annotation = annotation;                   // line 7
    }
    pinView.AnimatesDrop = true;                       // line 8
    pinView.CanShowCallout = true;
    pinView.PinColor = ma.Color;
    return pinView;
    };
```

Changes from the previous implementation of GetViewForAnnotation are:

+   - Line 3 shows DequeueReusableAnnotation requesting an existing MKPinAnnotationView from the MKMapViews unused object queue, using the identifier "mypin".
+   - Line 5 shows the creation of a new object if null was returned (meaning there was no object to reuse). The reuseidentifier "mypin" is passed to the new object: This is how the MKMapView distinguishes different types of views in the unused object queue.
+   - Line 7 shows the annotation to be displayed being assigned to a re-used View object.
+   - Lines 8, 9, and 10 set properties on the View before it is returned to the map for display.

To conform to Apple's Human Interface Guidelines most mapping applications use the standard MKPinAnnotationView to place markers, which means you can use a single re-use identifier to retrieve those objects from the queue. If you create your own subclasses of MKAnnotationView, you should use different reuseidentifier strings for each different type of view, otherwise you might get unexpected results. The code would check some property of the annotation to see what view is required and then call DequeueReusableAnnotation with the correct reuseidentifier before trying to create the object.

# ## Using the Geocoding Feature

Geocoding functionality is not directly provided by any of the built-in frameworks but is a very useful feature of location-aware applications. One of the great advantages of MonoTouch is the vast array of