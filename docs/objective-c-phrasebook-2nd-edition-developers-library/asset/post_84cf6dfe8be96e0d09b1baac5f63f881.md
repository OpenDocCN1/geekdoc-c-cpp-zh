
the notification queue repeatedly is quite cheap, and it can automatically send the notification just once.

If you use the longer method for queuing notifications, one of the parameters is coalesceMask:, which determines how notifications should be combined. You can combine notifications with the same name, notifications with the same sender, or both.

Coalescing is most useful with the NSPostWhenIdle posting style. You can send the same notification a lot of times when your code is busy and then, when there are no other events left to handle, the notification queue will post just one copy of the notification. This is ideal for bits of code that trigger some low-priority bookkeeping work.

## Sending Notifications Between Applications

```
[c addObserver: self
selector: @selector(myProcessStarted:)
name: ProcessDidStart
object: nil
suspensionBehavior: NSNotificationSuspensionBehaviorHold];
```

From: distributedNotify.m

The loose coupling provided by notifications is so useful that it is extended within the Foundation framework to provide a (simple) mechanism for communication between applications. The NSDistributedNotificationCenter class is a subclass of NSNotificationCenter that broadcasts notifications to other applications. This extension requires some changes. A normal notification has a sender associated with it, which is a pointer to some object. A pointer to an object is not particularly useful in a process with another address space, so distributed notifications use a string as the sender. This can be anything that you like, but it's usually the application name.

Notifications can have dictionaries associated with them. Within an application, these dictionaries can contain any objects, but for broadcast they are restricted to objects that can be stored in property lists (see Chapter 9).

Note: On OS X, there is only a single type of distributed notification center, sending notifications to applications owned running with the same user ID as the sender. GNUstep provides two others, one for communicating with all applications on a computer, irrespective of the user, and one for broadcasting notifications across the local network.

The delivery semantics for distributed notifications are also somewhat different. When you post a (normal) notification, it is delivered synchronously. The sending object already has control of the CPU. The stack frame for its method is at the top of the stack and it is free to delegate program flow to the notification center, which then delegates it to the notification listeners.

With a distributed notification, this is not the case. You can't just interrupt whatever another process is doing in the middle of a function¹ and so you must wait until a convenient point.

¹Well, you can; signals do exactly that, but the things you can do from a signal handler are quite limited.

Distributed notifications handle this by interfacing with the run loop. To receive distributed notifications, you must be using NSRunLoop. The distributedNotify.m example is a simple program that writes a log message whenever a new instance of itself is started.

The -init method of this class does all of the real work. First, it registers an observer for a distributed notification. The object is nil, so it will receive this notification from any sender. Then it constructs the notification. The user info dictionary contains a single key-value pair storing the process ID.

After it's posted the notification, it starts the run loop. The program will then sit in a blocking state until some run loop events happen. Only one event has a handler defined in this program, so all that it will ever do is receive a -newCopyStarted: message whenever a ProcessDidStart notification is posted, which will only happen when another copy of this program is run.

```
- (id)init
{
    NSDistributedNotificationCenter *c =
    [NSDistributedNotificationCenter
     defaultCenter];

    [c addObserver: self
          selector: @selector(newCopyStarted:)
            name: ProcessDidStart
          object: nil
    suspensionBehavior:NSNotificationSuspensionBehaviorHold];

    NSProcessInfo *pInfo =
    [NSProcessInfo processInfo];
    NSString *pid = [NSString stringWithInt:
                     [pInfo processIdentifier]];
    NSDictionary *userInfo =
    [NSDictionary dictionaryWithObject: pid
                                forKey: @"pid"];

    [c postNotificationName: ProcessDidStart
                     object: [NSProcessInfo processName]
                   userInfo: userInfo
                     options: 0];
    [[NSRunLoop currentRunLoop] run];
}
```

From: distributed/Notify.m

If you compile and run this example, you will see that it receives its own notification, so it will tell you that it has started. If you run another copy, you will get a log message from each running instance telling you about the new one.

This is quite a trivial example, but it's easy to use distributed notifications for more complex events. I use them in XMPPKit, for example, to notify all running applications when the user changes online state. Other programs listen for this and can push the new status message to microblogging sites.

## Network Access

The standard cross-platform way of writing network-aware applications is the Berkeley Sockets API. This was written as part of the same grant that developed the TCP/IP and is designed to be protocol-agnostic.

Most languages have an implementation of this API. In Objective-C, you are, as always, free to use the C version, which provides all of the power of the low-level interfaces.

Most of the time, however, this is a lot of effort for very little gain. The Foundation framework provides several classes that make it easier to write networked applications. Using these abstractions sometimes loses you some of the power of the lower-level APIs, but not much.

### Wrapping C Sockets

```
return
[[NSFileHandle alloc]
initWithFileDescriptor: s
closeOnDealloc: YES]
autorelease];
```

From: NSFileHandle+Socket.m

We looked briefly at the NSFileHandle class in Chapter 13 and I mentioned that it wrapped a file descriptor. The socket API was designed based on the UNIX everything-is-a-file-even-when-it-doesn't-make-sense model, so sockets are also file descriptors. You can use the same function calls for reading from and writing to a socket that you can use with any other file descriptor.

You can also use an NSFileHandle to wrap a socket. This lets you use the low-level APIs to create a socket to your exact specifications, then use a more abstract way of interacting with the created socket. If you need to use any parts of the low-level socket API that are not conveniently exposed by the higher-level APIs then this is the only solution that you can use. In other cases, it is still often the most convenient one.

The biggest advantage of wrapping your socket in a file descriptor object is that you can easily integrate it with the run loop. This lets you very easily write event-driven socket code. The other big advantage is that you can use Objective-C reference counting for your socket. If you pass YES as the argument to the closeOnDealloc: argument when you create the NSFileHandle, then the file descriptor will be closed when the object is deallocated.

Note: Remember that the aim of Objective-C was to make life easier for C programmers. Don't use Objective-C APIs just for the sake of it, only use them when they make more sense as a solution to your specific problem than the C APIs. Using an Objective-C API that is just a trivial wrapper around the C API adds overhead and complexity, but doesn't make your code any easier to maintain.

If you send a -waitForDataInBackgroundAndNotify message to your object, it will be added to the list of file descriptors that the run loop polls. At the next run loop iteration, if there is data waiting then the NSFileHandle object will post a notification. If you have registered a handler for this notification, then you can read the new data.

The documentation for this method is somewhat misleading. It claims that this method will create another thread. In fact, on OS X the run loop uses the kqueue() API and calling this

1 GNUstep may use poll() or select() instead.
