```
NSLog(@"Error creating context*");
return nil;
}
```

```
// Draw source into context bytes
CGContextRef * = (CGContext *){ size = sourceImage.size};
CGContextDrawImage(context, rect, sourceImage.CGImage);
```

```
// Create NSData from bytes
NSData *data =
[NSData dataWithBytes:CGBitmapContextGetData(context)
length:width * height * 4]);
CGContextRelease(context);
return data;
}
```

```
// Store the bitmap data into an NSData instance variable
- (instancetype)initWithImage:(UIImage *)anImage
{
self = [super initWithImage:anImage];
if (self) {
self.userInteractionEnabled = YES;
data = getBitmapFromImage(anImage);
}
return self;
}
```

```
// Does the point hit the view?
- (BOOL)pointInside:(CGPoint)point withEvent:(UIEvent *)event
{
if (![CGRectContainsPoint:self.bounds, point]) return NO;
Byte *bytes = (Byte *)data.bytes;
uint offset = alphaOffset(point.x, point.y, self.image.size.width);
return (bytes[offset] > 85);
}
```

# Get This Recipe's Code

To find this recipe's full sample project, point your browser to https://github.com/erica/ iOS-7-Cookbook and go to the folder for Chapter 1.