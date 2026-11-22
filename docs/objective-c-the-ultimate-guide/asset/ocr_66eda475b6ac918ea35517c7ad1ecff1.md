```
- (void)purchaseMyProduct:(SKProduct*)product;
- (IBAction)purchase:(id)sender;
@end
```

+   • Step 11: Make the following changes to ViewController.m:

```
#import "ViewController.h"
#define KTutorialPointProductID
@"com.tutorialPoints.testApp.testProduct"

@interface ViewController ()
@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    // Adding the activity indicator
    activityIndicatorView =
    [[UIActivityIndicatorView alloc]
    initWithActivityIndicatorStyle:UIActivity
    IndicatorViewStyleWhiteLarge];
    activityIndicatorView.center = self.view.
    center;
    [activityIndicatorView hidesWhenStopped];
    [self.view addSubview:activityIndicatorView];
    [activityIndicatorView startAnimating];

    //Hide the purchase button initially
    purchaseButton.hidden = YES;
    [self fetchAvailableProducts];
}

- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can recreate.
}

- (void)fetchAvailableProducts {
    NSSet *productIdentifiers = [NSSet
    setWithObjects:kTutorialPointProductID,nil];
```