
```
{
    [DllImport("Kernel32.dll")]
    static extern int Sleep(long dwMilliseconds);
    public Form1()
    {
        InitializeComponent();
    }

    private void Form1_Load(object sender, EventArgs e)
    {
        MessageBox.Show("Starting of 5000 ms...");
        Sleep(5000);
        MessageBox.Show("End of 5000 ms...");
    }
}
```

## (B) When we use windows API in .NET is it managed or unmanaged code?

Windows API in .NET is unmanaged code.

> Note: Even though VB6 and VC++ has gone off still many people do ask these old questions again and again. Still there are decent old application which are working with COM very much fine. So interviewer still asks you these questions so that those application's can be ported to .NET. So let's play some old music... By the way my favourite music is Kishore, what's yours???

## (I) What is COM?

Microsoft's COM is a technology for component software development. It is a binary standard which is language independent. DCOM is a distributed extension of COM.

## (A) What is Reference counting in COM?

Reference counting is a memory management technique used to count how many times an object has a pointer referring to it. The first time it is created, the reference count is set to one. When the last reference to the object is nulled, the reference count is set to zero and the object is deleted. Care must be exercised to prevent a context switch from changing the reference count at the time of deletion. In the methods that follow, the syntax is shortened to keep the scope of the discussion brief and manageable.

## (A) Can you describe IUnknown interface in short?

Every COM object supports at least one interface, the IUnknown interface. All interfaces are classes derived from the base class IUnknown. Each interface supports methods access data and perform operations transparently to the programmer. For example, IUnknown supports three methods, AddRef(), Release(), and QueryInterface(). Suppose that pInterf is a pointer to an IUnknown. pInterf->AddRef() increments the reference count. pInterf->Release() decrements the reference count, deleting the object when the reference count reaches zero. pInterf->QueryInterface( IDesired, pDesired) checks to see if the current interface (Unknown) supports another interface. IDesired creates an instance (via a call to CoCreateInstance()) of the object if the reference count is zero (the object does not yet exist), and then calls pDesired->AddRef() to increment the reference count (where pDesired is a pointer to IDesired) and returns the pointer to the caller.

## (I) Can you explain what is DCOM?

DCOM differs from COM in that it allows for creating objects distributed across a network, a protocol for invoking that object's methods, and secures access to the object. DCOM provides a wrapper around COM, hence it is a backwards compatible extension. DCOM uses Remote Procedural Calls (RPC) using Open Software Foundation's Distributed Computing Environment.

These RPC are implemented over TCP/IP and named pipes. The protocol which is actually being used is registered just prior to use, as opposed to being registered at initialization time. The reason for this is that if a protocol is not being used, it will not be loaded.

In order to inform an object that the client is still alive, periodic pinging is used. Hence, when the client has died and no ping has been received (to refresh it) before the expiration time, the server object will perform some clean up tasks (including decrementing its reference count).

Since RPC across a network are typically slow (compared to processes residing on the same machine), DCOM sends multiple requests in the same call. For example, in COM, the program performs a QueryInterface, one interface at a time. In DCOM, multiple QueryInterfaces are all clustered into one call.

This clustering optimization trick is also used when creating an instance of the object and serializing it with data. Since these two operations usually occur together, DCOM allows one method which will perform both operations in one call without waiting for an acknowledgment from the first task before performing the second one.

Similarly, when a client pings its server object, he can do it in one call. Moreover, if there are multiple clients sending pings to multiple servers, an optimization is made where the multiple pings going to the same object are consolidated into just one ping. This is to cut down on the use of precious bandwidth used only for pinging.

The client has the control to set the computer which will be responsible for the lifetime of the object. That is to say, these objects are not created just somewhere where the system resources and access privileges allow for it.

Call security is implemented in all four ways: authentication (to prevent false clients from impersonating the true client), authorization (to insure that a client only does what it is authorized to do), data integrity (to insure that data was not tampered with during transit) and data privacy (to insure that only designated sources can read it). The security issues are handled as they are on operating systems. The client gives the server various access privileges to access memory or disk space

## (A) How to implement DTC in .NET?

DTC is implemented using COM+.

Following are the steps to implement COM+ in .NET :

- “EnterpriseServices” namespace has all the classes by which we can implement DTC in .NET. You have to add reference “EnterpriseServices” namespace.

![](img/2f7f6d57daf7bad0a388e880ce82d059_64_0.png)

Figure : 2.3 Add reference to EnterpriseServices.

- Your class must derive from “ServicedComponent” object.

- Then you have to define your class with the transaction attribute (For all transaction attribute look the down question)

```
[ Transaction(TransactionOption.RequiresNew) ]
```

After the class level transaction type is defined. It's time to define at the method level the AutoComplete attribute. Autocomplete attribute says that if no exception is thrown then mark its part of the transaction as being okay. This helps cut down on the amount of code required. If the implementation sets AutoComplete to false, or omits it all together, then we would need to manage the transaction manually. To manually control the transaction you will need to use the ContextUtil class and its static members. Following is small snippet of ContextUtil:

```
public void SampleFunction()
{
    try
    {
        // Do something to a database
        // ...
        // Everything okay so far Commit the transaction
        ContextUtil.SetComplete();
    }
    catch(Exception)
    {
        // Something went wrong Abort and Rollback the Transaction.
        ContextUtil.SetAbort();
    }
}
```

- Component derived from “ServicedComponent” should be strong named as they run under COM+.
- Once the classes are compiled using the strong name. Register the Component in COM+ services using
  regsvcs c:\\DllPath\\TransactionComponent.dll
- You can see that the component is registered using the COM+ explorer.

## (A) How many types of Transactions are there in COM+ .NET?

There are 5 transaction types that can be used with COM+. Whenever an object is registered with COM+ it has to abide either to these 5 transaction types.

- **Disabled** : There is no transaction. COM+ does not provide transaction support for this component.
- **Not Supported** : Component does not support transactions. Hence even if the calling component in the hierarchy is transaction enabled this component will not participate in the transaction.
- **Supported** : Components with transaction type support will be a part of the transaction. This will be only if the calling component has an active transaction. If the calling component is not transaction enabled this component will not start a new transaction.
- **Required** : Components with this attribute require a transaction i.e. either the calling should have a transaction in place else this component will start a new transaction.
- **Required New** : Components enabled with this transaction type always require a new transaction. Components with required new transaction type instantiate a new transaction for themselves every time.
