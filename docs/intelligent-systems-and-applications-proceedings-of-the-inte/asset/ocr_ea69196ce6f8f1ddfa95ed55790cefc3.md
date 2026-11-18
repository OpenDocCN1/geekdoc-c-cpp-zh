![](bbox=[0.18, 0.08, 0.82, 0.5])

limitation of pages, we omit the service of general public users which is similar to Telenursing service for care takers.

# ## 3 Implementation

The operating system of our system is Windows 7 and the integrated development environment is Eclipse 4.3 kepler. The programming languages are Java and XML, and the operating system on the mobile device Sony xperia ZI that we adopt is Google Android 4.1 Jelly Bean. The communication methods contain wireless and cellular network. We use the Bluetooth 2.1 which is the most stable version. In particular, we use Google App Engine (GAE) as our cloud platform.

In our system, we deploy our main program on the GAE, and use Datastore API as our storage. Once the mobile device got physiological data from medical device, the system will transmit the data to the Datastore API where is the place to store the data. After that, our system will do analysis according to the data as soon as possible, then returns the result to the mobile device.