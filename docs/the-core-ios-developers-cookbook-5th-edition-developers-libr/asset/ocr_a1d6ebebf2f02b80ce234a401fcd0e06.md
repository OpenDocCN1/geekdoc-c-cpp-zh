```
```objc
timeIntervalSinceDate:firstTouchDate];
NSLog(@"Transit duration: %0.2f*", duration);
float maxDuration = 2.0f;
if (duration > maxDuration)
{
    NSLog(@"Excessive duration*");
    return CGRectZero;
}
```
```

```
```objc
// Test 2: Direction changes should be limited to near 4
int inflections = 0;
for (int i = 2; i < [points.count - 1]; ++)
{
    float deltx = dx(POINT(i), POINT(i-1));
    float delty = dy(POINT(i), POINT(i-1));
    float px = dx(POINT(i-1), POINT(i-2));
    float py = dy(POINT(i-1), POINT(i-2));
    if ((sign(deltx) != sign(px) || (sign(delty) != sign(py)))
        inflections++;
}
```
```

```
```objc
if (inflections > 5)
{
    NSLog(@"Excessive inflections*");
    return CGRectZero;
}
```
```

```
```objc
// Test 3: Start and end points near each other
float tolerance = [[UIApplication sharedApplication]
    keyWindow] bounds].size.width / 3.0f;
if ([distance(POINT(0), POINT(points.count - 1)) > tolerance)
{
    NSLog(@"Start too far from end*");
    return CGRectZero;
}
```
```

```
```objc
// Test 4: Count the distance traveled in degrees
CGRect rect = boundingRect(points);
CGPoint center = GEORectGetCenter(circle);
float distance = ABS(acos(dotproduct(
    pointWithOrigin(POINT(0), center),
    pointWithOrigin(POINT(i), center)));
for (int i = 1; i < [points.count - 1]; ++)
    distance ++ ABS(acos(dotproduct(
```
```