```
tl.Longitude = Math.Min(tl.Longitude, an.Coordinate.Longitude);
tl.Latitude = Math.Max(tl.Latitude, an.Coordinate.Latitude);
br.Longitude = Math.Max(br.Longitude, an.Coordinate.Longitude);
br.Latitude = Math.Min(br.Latitude, an.Coordinate.Latitude);
}
var center = new CLLocationCoordinate2D
(
    // divide the range by two to get the center
    Latitude = tl.Latitude - (tl.Latitude - br.Latitude) * 0.5
    Longitude = tl.Longitude + (br.Longitude - tl.Longitude) * 0.5
);
var span = new MKCoordinateSpan
(
    // calculate the span, with 20% margin so pins aren't on the edge
    LatitudeDelta = Math.Abs(tl.Latitude - br.latitude) * 1.2
    LongitudeDelta = Math.Abs(br.Longitude - tl.Longitude) * 1.2
);
var region = new MKCoordinateRegion( Center : center, Span : span);
region = Map.RegionThatFits (region); // adjusts zoom level too
Map.SetRegion(region, true); // animated transition
Map.ShowsUserLocation = userIsVisible;
}
Mapping04aMain.cs
```

The math is fairly self-explanatory — at the end you have calculated a center-point and rectangle bounded by the outermost Annotations (plus a 20% buffer so the pins aren’t obscured). The RegionThatFits method takes this information and adjusts it to return a Region that fits the maps view, which is then supplied to SetRegion with the parameter to animate the changed view.

> The algorithm used to find the appropriate zoom level and bounding box was inspired by the Objective-C example on this site: http://codisalc.com/blog/zoom-mkmapview-to-fit-annotations

# Functional Annotations

The default pin callout is not very functional — in the Maps application there is an icon and a disclosure button on either side of the callout text. Add the code in Listing 7-8 where the Listing 7-7 says //TODO: (don’t forget to also include a wrox.png image in your MonoTouch solution and set its Build Action to Content) to improve the callout’s appearance and functionality. The image file and completed code is in the chapter download folder Mapping05.

```
LISTING 7-8: Setting accessory views (Mapping05Main.cs)
// Left callout image
UIImage img = UIImage.FromFile("wrox.png");
UIImageView imageView = new UIImageView();
imageView.Image = img;
pinView.LeftCalloutAccessoryView = imgView;
// Right callout button
```