```
if (counts>0) {
    validProducts = response.products;
    validProducts = [response.products
    objectAtIndex:0];

    if ([validProduct.productIdentifier
    isEqualToString:kTutorialPointProductID])
    {
    [productTitleLabel setText:[NSString
    stringWithFormat:@"Product Title: %@",validProduct.
    localizedTitle]];
    [productDescriptionLabel
    setText:[NSString stringWithFormat:@"Product Desc: %@",validProduct.
    localizedDescription]];
    [productPriceLabel setText:[NSString
    stringWithFormat:@"Product Price: %@",validProduct.
    price]]);
    } else {
    UIAlertView *tmp = [[UIAlertView alloc]
    initWithTitle:@"Not-Available"
    message:@"No products to purchased"
    delegate:self
    cancelButtonTitle:nil
    otherButtonTitles:@"OK", nil];
    [tmp show];
    }

    [activityIndicatorView stopAnimating];
    purchaseButton.hidden = NO;
}
@end
```

Note: We must change the value of kTutorialPointProductID to the productID we established for our In-App Purchase. We may add several products by modifying the NSSet of productIdentifiers in fetchAvailableProducts. Handle the purchase-related actions for the product IDs we add in the same way.