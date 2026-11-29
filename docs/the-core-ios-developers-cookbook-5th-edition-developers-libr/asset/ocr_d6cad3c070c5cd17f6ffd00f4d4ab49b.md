```
```
scrollView.delegate = self;
[self.view addSubview:scrollView];
PREPCONSTRAINTS(scrollView);
ALIGN_VIEW_LEFT(self.view, scrollView);
ALIGN_VIEW_RIGHT(self.view, scrollView);
ALIGN_VIEW_TOP(self.view, scrollView);
ALIGN_VIEW_BOTTOM(self.view, scrollView);
scrollView.images = @[[UIImage imageNamed:@"bird"],
                       [UIImage imageNamed:@"ladybug"],
                       [UIImage imageNamed:@"flowers"],
                       [UIImage imageNamed:@"sheep"]];

pageControl = [[UIPageControl alloc] init];
pageControl.numberOfPages = scrollView.images.count;
pageControl.currentPage = 0;
pageControl.pageIndicatorTintColor = [UIColor grayColor];
pageControl.currentPageIndicatorTintColor =
[UIColor redColor];
[pageControl addTarget:self
                  action:@selector(handlePageControlChange:)
        forControlEvents:UIControlEventValueChanged];
[self.view addSubview:pageControl];
PREPCONSTRAINTS(pageControl);
ALIGN_VIEW_LEFT(self.view, pageControl);
ALIGN_VIEW_RIGHT(self.view, pageControl);
ALIGN_VIEW_BOTTOM_CONSTANT(self.view, pageControl, -20);
}

// Update the scrollView after page control interaction
// -(void)handlePageControlChange:(UIPageControl *)sender
{
    CGfloat offset =
    scrollView.frame.size.width * pageControl.currentPage;
    [scrollView setContentOffset:CGPointMake(offset, 0)
                     animated:YES];
}

// Update the page control after scrolling
// -(void)scrollViewDidEndDecelerating:(id)sender
{
    CGfloat distance = scrollView.contentOffset.x /
    scrollView.contentSize.width;
    NSInteger page = distance * pageControl.numberOfPages;
    pageControl.currentPage = page;
}

@end
```
```