+   • helpAnchor – An NSString to show when the Help anchor button is pressed in an alert panel.

Similar to NSException, the initWithDomain:code:userInfo function may be used to initialize NSError objects with specific data.

# ERROR DOMAINS

An error domain is essentially a namespace for error codes. Codes must be distinct within a single domain, although they may overlap with codes from different domains. In addition to avoiding code clashes, domains give information about the source of an issue. NSMachErrorDomain, NSOSIXErrorDomain, NSOSStatusErrorDomain, and NSCocoaError Domain are the four primary built-in error domains. The NSCocoaError Domain includes error codes for most of Apple's standard Objective-C frameworks; however, some frameworks define their own errors (e.g., NSXMLParserErrorDomain).

If we need to generate new error codes for your libraries and Apps, we should always add them to your error domain; you should never expand any predefined error domains. Creating our domain is a simple endeavor. Because domains are just strings, we need to specify a string constant that does not clash with any of the application's other error domains. Apple recommends that domains use the form of com.<company>.<project>. ErrorDomain.

# DETECTING ERRORS

There are no language constructs devoted to handling NSError objects (though several built-in classes are designed to handle them). They are intended for use with functions that return an object when successful and nil when unsuccessful. Following is the standard approach for capturing errors:

+   • Declare a variable named NSError. It does not need allocation or initialization.

+   • Pass this variable as a double pointer to a potentially error-prone function. If anything goes wrong, the function will utilize this reference to log error-related information.

+   • Check the function's return value for success or failure. If the action was unsuccessful, we may use NSError to handle or show the problem.