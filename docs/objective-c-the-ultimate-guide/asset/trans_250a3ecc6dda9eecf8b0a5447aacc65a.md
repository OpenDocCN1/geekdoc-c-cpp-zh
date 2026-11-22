

```
[mapView addAnnotation:newAnnotation];
CLLocationCoordinate2D location2;
location2.latitude = (double) 38.323239;
location2.longitude = (double) -142.023919;
MapAnnotation *newAnnotation2 = [[MapAnnotation alloc]
initWithTitle:@"Test annotation"
andCoordinate:location2];
[mapView addAnnotation:newAnnotation2];
[self.view addSubview:mapView];
}

// When map annotation point is added, zoom it
(1500 range)
- (void)mapView:(MKMapView *)mv
didAddAnnotationViews:(NSArray *)views {
MKAnnotationView *annotationView = [views objectAtIndex:0];
id <MKAnnotation> mp = [annotationView annotation];
MKCoordinateRegion region =
MKCoordinateRegionMakeWithDistance
([mp coordinate], 1500, 1500);
[mv setRegion:region animated:YES];
[mv selectAnnotation:mp animated:YES];
}

- (void)didReceiveMemoryWarning {
[super didReceiveMemoryWarning];
// Dispose of any resources that can recreate.
}
@end
```

## iOS 应用内购买

应用内购买用于获取额外内容或升级应用程序的功能。

涉及的步骤

- Step 1: 确保在 iTunes Connect 中拥有唯一的 App ID，并在 Xcode 中使用相应的配置文件更新应用程序的 bundle ID 和代码签名。
- Step 2: 创建新应用程序并更新其信息。更多信息可在 Apple 的 Add new apps 文档中查阅。
- Step 3: 现在在应用程序的“Manage In-App Purchase”页面中添加新产品以进行应用内购买。
- Step 4: 确保已设置应用程序的银行信息。应用内购买正常运行必须配置此信息。使用应用 iTunes Connect 页面上的 Manage Users 选项创建测试用户帐户。
- Step 5: 以下步骤涉及处理代码并为我们的应用内购买设计用户界面。
- Step 6: 使用 iTunes Connect 中指定的 bundle identifier 创建单视图应用程序。
- Step 7: 更新 ViewController.xib 文件。
- Step 8: 为三个标签和按钮创建 IBOutlet。将它们命名为 productTitleLabel、productDescriptionLabel、productPriceLabel 和 purchaseButton。
- Step 9: 选择我们的项目文件，然后是 targets，最后是 StoreKit framework。
- Step 10: 对 ViewController.h 进行以下更改：

```
#import <UIKit/UIKit.h>
#import <StoreKit/StoreKit.h>

@interface ViewController : UIViewController <SKProductsRequestDelegate, SKPaymentTransactionObserver> {
    SKProductsRequest *productsRequest;
    NSArray *validProducts;
    UIActivityIndicatorView *activityIndicatorView;
    IBOutlet UILabel *productTitleLabel;
    IBOutlet UILabel *productDescriptionLabel;
    IBOutlet UILabel *productPriceLabel;
    IBOutlet UIButton *purchaseButton;
}

- (void)fetchAvailableProducts;
- (BOOL)canMakePurchases;
- (void)purchaseMyProduct:(SKProduct*)product;
- (IBAction)purchase:(id)sender;
@end
```

- Step 11: 对 ViewController.m 进行以下更改：

```
#import "ViewController.h"
#define KTutorialPointProductID @"com.tutorialPoints.testApp.testProduct"

@interface ViewController ()
@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    // Adding the activity indicator
    activityIndicatorView = [[UIActivityIndicatorView alloc] initWithActivityIndicatorStyle:UIActivityIndicatorViewStyleWhiteLarge];
    activityIndicatorView.center = self.view.center;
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
    NSSet *productIdentifiers = [NSSet setWithObjects:kTutorialPointProductID,nil];
    productsRequest = [[SKProductsRequest alloc] initWithProductIdentifiers:productIdentifiers];
    productsRequest.delegate = self;
    [productsRequest start];
}

- (BOOL)canMakePurchases {
    return [SKPaymentQueue canMakePayments];
}

- (void)purchaseMyProduct:(SKProduct*)product {
    if ([self canMakePurchases]) {
        SKPayment *payment = [SKPayment paymentWithProduct:product];
        [[SKPaymentQueue defaultQueue] addTransactionObserver:self];
        [[SKPaymentQueue defaultQueue] addPayment:payment];
    } else {
        UIAlertView *alertView = [[UIAlertView alloc] initWithTitle:@"Purchases are disabled in your device" message:nil delegate:self cancelButtonTitle:@"Ok" otherButtonTitles:nil];
        [alertView show];
    }
}

- (IBAction)purchase:(id)sender {
    [self purchaseMyProduct:[validProducts objectAtIndex:0]];
    purchaseButton.enabled = NO;
}

#pragma mark StoreKit Delegate

- (void)paymentQueue:(SKPaymentQueue *)queue updatedTransactions:(NSArray *)transactions {
    for (SKPaymentTransaction *transaction in transactions) {
        switch (transaction.transactionState) {
            case SKPaymentTransactionStatePurchasing:
                NSLog(@"Purchasing");
                break;
            case SKPaymentTransactionStatePurchased:
                if ([transaction.payment.productIdentifier isEqualToString:kTutorialPointProductID]) {
                    NSLog(@"Purchased ");
                    UIAlertView *alertView = [[UIAlertView alloc] initWithTitle:@"Purchase is completed" message:nil delegate:self cancelButtonTitle:@"Ok" otherButtonTitles:nil];
                    [alertView show];
                }
                [[SKPaymentQueue defaultQueue] finishTransaction:transaction];
                break;
            case SKPaymentTransactionStateRestored:
                NSLog(@"Restored ");
                [[SKPaymentQueue defaultQueue] finishTransaction:transaction];
                break;
            case SKPaymentTransactionStateFailed:
                NSLog(@"Purchase failed ");
                break;
            default:
                break;
        }
    }
}

- (void)productsRequest:(SKProductsRequest *)request didReceiveResponse:(SKProductsResponse *)response {
    SKProduct *validProduct = nil;
    int counts = [response.products count];
    if (counts > 0) {
        validProducts = response.products;
        validProducts = [response.products objectAtIndex:0];
        if ([validProduct.productIdentifier isEqualToString:kTutorialPointProductID]) {
            [productTitleLabel setText:[NSString stringWithFormat:@"Product Title: %@", validProduct.localizedTitle]];
            [productDescriptionLabel setText:[NSString stringWithFormat:@"Product Desc: %@", validProduct.localizedDescription]];
            [productPriceLabel setText:[NSString stringWithFormat:@"Product Price: %@", validProduct.price]];
        } else {
            UIAlertView *tmp = [[UIAlertView alloc] initWithTitle:@"Not-Available" message:@"No products to purchased" delegate:self cancelButtonTitle:nil otherButtonTitles:@"OK", nil];
            [tmp show];
        }
        [activityIndicatorView stopAnimating];
        purchaseButton.hidden = NO;
    }
}
@end
```

注意：我们必须将 kTutorialPointProductID 的值更改为为我们的应用内购买建立的 productID。我们可以通过修改 fetchAvailableProducts 中 productIdentifiers 的 NSSet 来添加多个产品。以相同的方式处理我们添加的 product ID 的购买相关操作。

检查我们是否已从设置屏幕登出您的帐户。当我们点击 Initiate Purchase 按钮时，选择 Use Existing Apple ID。输入测试帐户的正确用户名和密码。几秒钟后，我们将收到以下通知。

产品成功购买后，我们将收到一个警报。在显示此通知的位置，我们可以查看更改应用程序功能所需的代码。

## iOS iAd 集成

Apple 服务器使用 iAd 投放广告。iAd 协助我们从 iOS 应用程序中产生收入。

iAd 集成涉及的步骤

- Step 1: 开发一个基本的基于视图的应用程序。
- Step 2: 选择我们的项目文件，然后是 targets，最后是 frameworks 中的 iAd.framework。
- Step 3: 对 ViewController.h 进行以下更改：

```
#import <UIKit/UIKit.h>
#import <iAd/iAd.h>

@interface ViewController : UIViewController<ADBannerViewDelegate> {
    ADBannerView *bannerView;
}
@end
```

- Step 4: 对 ViewController.m 进行以下更改：

```
#import "ViewController.h"

@interface ViewController ()
@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    bannerView = [[ADBannerView alloc] initWithFrame:CGRectMake(0, 0, 330, 60)];
```

