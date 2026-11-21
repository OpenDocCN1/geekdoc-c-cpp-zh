# Storing State

Once your application is aware of these events, you can react to them appropriately. There is no stock answer here in terms of how you should read and write your applications state. But the simple high-level pattern is this: when your application is suspending, do a final save of its state, and when it is restarted after termination, restore the state. One attractive option is the use of local storage. Each application has default permissions to access the local storage area. (In our words, it isn’t a capability that needs to be explicitly declared.) For our image viewing app, if we wanted to store the page name of the current page, along with the filename of any currently loaded image, we could do that quite easily by a) creating a general object to store those items and b) serializing that object into local storage.

Saving into the application storage area can be accomplished via the familiar StorageFile class and serializer (commonly, DataContractSerializer). A great way to bootstrap your application state storage development is to take a look at a helper class delivered by Microsoft, called SuspensionManager. This class maintains a Dictionary object that in turn contains the objects making up your application’s state. If you add your state information to its dictionary, you can then call a SaveAsync method on the class, which will take care of serializing everything to disk:

Click here to view code image

```
//Save the current session state.
static async public Task SaveAsync()
{
    //Get the output stream for the SessionState file.
    StorageFile file = await
    ApplicationData.Current.LocalFolder.CreateFile:
    CreationCollisionOption.ReplaceExisting);
    using (StorageStreamTransaction transaction =
    await
    file.OpenTransactedWriteAsync())
    {
        //Serialize the session state.
        DataContractSerializer serializer = new
        DataContractSerializer(typeof(Dictionary<s-
        object>),
        knownTypes_);
        serializer.WriteObject(transaction.Stream.AsSt-
        sessionState_);
        await transaction.CommitAsync();
    }
}
```

Similarly, you can rehydrate your state information via its RestoreAsync method.

Click here to view code image

//Restore the saved session state.