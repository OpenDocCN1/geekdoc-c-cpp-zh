The protocol syntax is provided below.

```
@protocol ProtocolName
@required
// list of the required methods
@optional
// list of the optional methods
@end
```

The methods with the keyword @required are implemented in the classes that adhere to the protocol, whereas the methods with the keyword @optional are optional.

Here is the syntax:

```
@interface MyClass : NSObject <MyProtocol>
....
@end
```

This implies that any instance of MyClass will react not just to the methods stated directly in the interface but also to the methods needed in MyProtocol. There is no need to redeclare the protocol methods in the class interface; simply implementing the protocol suffices.

If you want a class to use several protocols, describe them as a comma-separated list. We have a delegate object that retains the reference to the protocol-implementing calling object.

An example is shown below.

```
#import <Foundation/Foundation.h>

@protocol PrintProtocolDelegate
- (void)processCompleted;

@end

@interface PrintClass :NSObject {
    id delegate;
}

- (void) printDetails;
```