```
{
    _pageNumber = newPageNumber;

    ([NSUserDefaults standardUserDefaults]
     setInteger:_pageNumber forKey:DEFAULTS_BOOKPAGE];
    [[NSUserDefaults standardUserDefaults] synchronize];

    SAFE_PERFORM_WITH_ARG(bookDelegate,
                          @selector(bookControllerDidTurnToPage:),
                          @[_pageNumber]);
}

// Request view controller from delegate
- (UIViewController *)controllerAtPage:(NSInteger)aPageNumber
{
    if ([bookDelegate respondsToSelector:@selector(viewControllerForPage:)])
    {
        UIViewController *controller =
        [bookDelegate viewControllerForPage:aPageNumber];
        controller.view.tag = aPageNumber;
        return controller;
    }
    return nil;
}

// Update interface to the given page
// (void)fetchControllersForPage:(NSInteger)requestedPage
// orientation:(UIInterfaceOrientation)orientation
{
    BOOL sideBySide = [self useSideBySide:orientation];
    NSInteger numberOfPagesNeeded = sideBySide ? 2 : 1;
    NSInteger currentCount = self.viewControllers.count;

    NSInteger leftPage = requestedPage;
    if (sideBySide && (leftPage % 2))
        leftPage = floor(leftPage / 2) * 2;

    // Only check against current page when count is appropriate
    if (currentCount == numberOfPagesNeeded)
    {
        if (_pageNumber == requestedPage) return;
        if (_pageNumber == leftPage) return;
    }

    // Decide the prevailing direction, check new page against the old
    UIPageViewControllerNavigationDirection direction =
```