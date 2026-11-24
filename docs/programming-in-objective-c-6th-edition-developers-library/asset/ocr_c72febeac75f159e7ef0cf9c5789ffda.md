class. Here you synthesize the accessor methods for your `display` property.
Now edit your implementation file and add the `@synthesize` directive and `click1` method definition as shown in Program 21.1. (Note that Xcode added some “stub” methods in your implementation file that we won’t be modifying.)

# Program 21.1 CMViewController.m

Click here to view code image

```
#import "CMViewController.h"

@interface CMViewController ()

@end

@implementation CMViewController

@synthesize display;

- (IBAction) click1
{
    display.text = @"1";
}

- (void)viewDidLoad
{
    [super viewDidLoad];
    // Do any additional setup after loading the view, typically from a nib.
}

- (void)didReceiveMemoryWarning
{
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can be recreated.
}

@end
```

Note that Xcode added a class extension to your class that you can use to define private methods and properties:

@interface ViewController ()

@end

Private methods are methods that will be used only from within the implementation section of your class. (Chapter 11, “Categories and Protocols,” covered class extensions.)

The `click1` method sets the outlet variable `display` to the string `1` by setting `UILabel`’s `text` property. After you connect the pressing of the button to the invocation of this method, it can perform the desired action of putting a `1` into the display in the iPhone’s window. To make the connection, you must now learn how to use the interface design tool built into Xcode.