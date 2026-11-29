# Exploring XIB and Storyboard Views

Many Xcode users create views and view controllers in Interface Builder (IB), using storyboards and XIB files rather than building them directly in code. The following snippet demonstrates how to use Recipe 4-1 to deconstruct views loaded from these resources:

```
UIView *sampleView = [[NSBundle mainBundle]
loadNibNamed:@"Sample" owner:self options:NULL objectAtIndex:0];
if (sampleView) {
    NSMutableString *outstring = [NSMutableString string];
    {self dumpView:sampleView atIndent:0 into:outstring};
    NSLog(@"Dumping sample view: %@", outstring);
}
```

```
UIStoryboard *storyboard = [UIStoryboard
storyboardWithName:@"Sample" bundle:[NSBundle mainBundle]];
UIViewController *vc = [storyboard instantiateInitialViewController];
if (vc.view) {
    NSMutableString *outstring = [NSMutableString string];
    {self dumpView:vc.view atIndent:0 into:outstring};
    NSLog(@"Dumping sample storyboard: %@", outstring);
}
```

The sample code for Recipe 4-1 includes sample XIB and storyboard files. You can edit them yourself and test the view by dumping code to see how the underlying structure matches the presentation you create in IB.

# Recipe: Querying Subviews

A view stores an array of its children. Retrieve the array via the subviews property. The child views are always drawn after the parent, in the order in which they appear in the subviews array. These views drawn in order from back to front, and the subviews array mirrors that drawing pattern. Views that appear later in the array are drawn after views that appear earlier.

The subviews property returns just those views that are immediate children of a given view. At times, you might want to retrieve a more exhaustive list of subviews, including the children’s children. Recipe 4-2 introduces allSubviews(), a simple recursive function that returns a full list of subviews for any view. Call this function with a view’s window (via view.window) to return a complete set of views appearing in the UIWindow that hosts that view. This list is useful when you want to search for a particular view, such as a specific slider or button.

Although it is not typical, iOS applications may include several windows, each of which can contain many views, some of which may be displayed on an external screen. Recover an exhaustive list of all application views by iterating through each available window. The allApplicationViews() function in Recipe 4-2 does exactly that. A call to [UIApplication