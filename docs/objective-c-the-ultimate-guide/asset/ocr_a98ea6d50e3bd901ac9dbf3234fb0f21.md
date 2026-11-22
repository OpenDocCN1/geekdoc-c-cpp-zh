The cache can also disable by setting cache policy to .notAllowed. It prevents storing cache in memory or disk.

# RESUME BACKGROUND DISCLOSURE OF SCREENSHOT DATA

```
@property (UIImageView *)backgroundImage;
- (void)applicationDidEnterBackground:(UIApplication *)
* )application {
    UIImageView *myBanner = [[UIImageView alloc]
    initWithImage:@"overlayImage1.jpg"];
    self.backgroundImage = myBanner;
    [self.window addSubview:myBanner];
}
```

+   Unsafe communication: It is not suggested to utilize insecure protocols such as HTTP, FTP, and so on.

Sending sensitive data across other channels should be avoided (e.g., SMS, MMS, or notifications).

All communication should take place over a secure channel that supports the following:

+   SSL versions of protocols are not supported.
+   Ciphers with less than 128 bits are not supported.
+   Disable the cipher suites NULL, MD5, SHA1, MD4, RC4, and CBC.
+   SSL certificates must be valid and issued by a CA.
+   App Transport Security is enabled by default in iOS 9 and later (ATS).
+   Correctly implement ATS Exceptions.
+   Ensure that no self-signed or incorrect certificates are allowed in any NSURL calls.
+   It is recommended that only TLSv1.2 and TLSv1.3 be supported.
+   To prevent MiTM attacks, use SSL pinning.

# SSL PINNING

This may accomplish by developing it from scratch or by utilizing one of the frameworks listed below:

+   AFNetworking offers a comprehensive network library solution.

TrustKit is an open-source framework that simplifies the implementation of SSL pinning on both Objective-C and Swift.