```
NSLog(@"Purchasing");
break;

case SKPaymentTransactionStatePurchased:
    if ([transaction.payment.
productIdentifier
    isEqualToString:kTutorialPointProduc
tID}) {
        NSLog(@"Purchased ");
        UIAlertView *alertView =
[[UIAlertView alloc] initWithTitle:
@"Purchase is completed"
@"Purchase is completed"
message:nil
delegate:self
cancelButtonTitle:@"Ok"
otherButtonTitles:nil];
[alertView show];
}
[[SKPaymentQueue defaultQueue] finishT
ransaction:transaction];
break;

case SKPaymentTransactionStateRestored:
    NSLog(@"Restored ");
    [[SKPaymentQueue defaultQueue] finishT
ransaction:transaction];
    break;

case SKPaymentTransactionStateFailed:
    NSLog(@"Purchase failed ");
    break;
default:
    break;
}
}

- (void)productsRequest:(SKProductsRequest *)
request
didReceiveResponse:(SKProductsResponse *)response
{
    SKProduct *validProduct = nil;
    int counts = [response.products count];
```