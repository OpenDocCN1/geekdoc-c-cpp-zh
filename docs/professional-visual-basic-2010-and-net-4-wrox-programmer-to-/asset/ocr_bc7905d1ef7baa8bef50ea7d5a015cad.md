```
SQL = String.Format("UPDATE Accounts SET Amount = {0} WHERE Name = '{1}'", _ CurrentValue + amount, account) cmdUpdate = New SqlCommand(SQL, conn) cmdUpdate.ExecuteNonQuery() Finally If Not com Is Nothing Then com.Close() End If End Try End If End Sub
```

Code snippet from Transactions

The business logic component is complete. Let's see how you can bring it under the control of Enterprise Services. First, of course, you need to build your DLL. Select Build Transactions from the Build menu.

Why was the divide by zero error included? This gives you a chance to see what happens at the transaction when an exception occurs in your code. The transaction will automatically fail and roll back, which means that your data will still be in a good state at the end.

# Registering Your Component

Because the Enterprise Services infrastructure is COM-oriented, you need to expose the .NET component as a COM component, and register it with Component Services. Component Services handles all transaction coordination; that is, Component Services tracks any changes and restores the data should the transaction fail. First, some changes to the component are needed to enable this COM interaction. Prepare to take a trip down memory lane.

All COM components must have a GUID (globally unique identifier) that uniquely identifies it to the COM infrastructure. This was done for you in Visual Basic 6.0, but .NET requires you to add a value. In addition, your component needs an attribute to make it visible to COM. You can set both of these in the Assembly Information dialog. Double-click My Project in the Solution Explorer. On the Application tab, click Assembly Information. You should already have a GUID assigned to your component. Check the option Make Assembly COM-Visible, as shown in Figure D-9. This makes all of the Public types visible to COM.

![](bbox=[0.61, 0.45, 0.93, 0.69])

FIGURE D-9

You should also update the Assembly Version fields as you make changes to the component.

> Chapter 28 contains more information about strong names and assemblies.

The problem is that the assembly is a private assembly. In order to make it available to the transaction framework, it needs to be a shared assembly. To do this, give the assembly a cryptographically strong name, generally referred to as its strong name.

Cryptographically strong means that the name has been signed with the private key of a dual key pair. This isn't the place to go into a long discussion about dual-key cryptography, but essentially a pair of keys is generated, one public and one private. If something is encrypted using the private key, it can only be decrypted using the public key from that pair, and vice versa. It is therefore an excellent tool for preventing