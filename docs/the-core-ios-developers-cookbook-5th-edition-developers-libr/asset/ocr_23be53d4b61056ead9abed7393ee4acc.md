button to the done: method. Name your navigation controller in the Attributes inspector so that you can use that identifier to load it.

You can either add the modal components to your primary storyboard or create them in a separate file. Recipe 7-2 loads a custom file (Modal_DeviceType.storyboard), but you can just as easily add the elements in your MainStoryboard_DeviceType file.

Recipe 7-2 provides the key pieces for creating modal elements. The presentation is performed in the application’s main view controller hierarchy. Here, users select the transition and presentation styles from segmented controls, but these are normally chosen in advance by the developer and set in code or in IB. This recipe offers a toolbox that you can test on each platform, using each orientation to explore how each option looks.

# Note

As of the initial iOS 7 release, a well-reported issue exists in the full-screen flip transition presented in Recipe 7-2. The navigation bar contents drop abruptly into position at the end of the animation. Hopefully, this issue will be resolved in a future iOS release.

# Recipe 7-2 Presenting and Dismissing a Modal Controller

```
// Presenting the controller
- (void)action:(id)sender
{
    // Load info controller from storyboard
    UIStoryboard *storyboard = [UIStoryboard storyboardWithName:
        (IS_IPAD ? @"Modal-iPad" : @"Modal-iPhone")
        bundle:[NSBundle mainBundle]];
    UINavigationController *navController =
        [storyboard instantiateViewControllerWithIdentifier:
        @"infoNavigationController"];

    // Select the transition style
    int styleSegment = [segmentedControl selectedSegmentIndex];
    int transitionStyles[4] = {
        UIModalTransitionStyleCoverVertical,
        UIModalTransitionStyleCrossDissolve,
        UIModalTransitionStyleFlipHorizontal,
        UIModalTransitionStylePartialCurl};
    navController.modalTransitionStyle =
        transitionStyles[styleSegment];

    // Select the presentation style for iPad only
    if (IS_IPAD)
    {
```