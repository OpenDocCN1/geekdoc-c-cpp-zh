```
{com.pragprog.hello.service.HelloService}={service.id=21}
No exported packages
Imported packages
org.osgi.framework; version="1.4.0"<System Bundle [0]>
org.osgi.util.tracker; version="1.3.3"<System Bundle [0]>
com.pragprog.hello.service; version="0.0.0"
<file:../hello-service/target/hello-service-1.0.0.jar [2]>
No fragment bundles
Named class space
com.pragprog.HelloWorld; bundle-version="1.0.1"[provided]
No required bundles
osgi>
```

If you look under the *Services in use:* heading, you'll find that this bundle is using the service published by the service bundle. And, it imports the com.pragprog.hello.service package that is exported by the service bundle.

We've seen the hello message. Now let's complete the story by stopping the bundle and seeing the goodbye message:

```
osgi> stop 1
Arrivederci!
osgi> ss
```

Framework is launched.

| id | State | Bundle |
|---|---|---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.0.v20080605-1900 |
| 1 | RESOLVED | com.pragprog.HelloWorld_1.0.1 |
| 2 | ACTIVE | com.pragprog.HelloWorldService_1.0.0 |

With that, we conclude our first adventure in OSGi. Although we've kept things simple, we've covered a lot of ground. We've become acquainted with two different OSGi containers (Equinox and Felix). We've also deployed a simple *Hello World* bundle in an OSGi container and seen it in action. And, we've expanded the *Hello World* example to be split across two bundles, one consuming a service published by the other. All of this serves as the basis for more OSGi adventure to come.