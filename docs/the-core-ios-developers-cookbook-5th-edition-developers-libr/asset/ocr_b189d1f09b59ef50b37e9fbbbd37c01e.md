![](bbox=[0.303, 0.083, 0.703, 0.523])

Figure 10-10 These custom item-by-item menus require cells to become the first responder.

# Recipe 10-9 Custom Collection View Cell Menus

```
-(BOOL)canBecomeFirstResponder
{
    return YES;
}

-(BOOL)canPerformAction:(SEL)action withSender:(id)sender
{
    if (action == @selector(ghostSelf)) return YES;
    if (action == @selector(popSelf)) return YES;
    if (action == @selector(rotateSelf)) return YES;
    if (action == @selector(colorize)) return YES;
    return NO;
}

-(void)tapped:(UIGestureRecognizer *)uigr
{
```