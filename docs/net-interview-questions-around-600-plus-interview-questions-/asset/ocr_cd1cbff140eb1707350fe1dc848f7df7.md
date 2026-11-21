# # LoadAddress

“Loadaddress” method loads the address in to collection base. Below is the pseudo-code for the same.

```
public void loadAddress()
{
    // before we load all the address clear the list collection
    List.Clear();
    // call the addressbookdb and and the get the address datareader
    objDatareader = objaddressBookDB.GetAddresses();
    // loop through the datareader and load the
    // collection of addressbooks
    while (objDatareader.Read())
    {
        AddressBook objAddressBook ;
        objAddressBook = new AddressBook();
        objAddressBook.addressId = objDatareader["Addressid"];
        objAddressBook.Address = objDatareader["Address"].ToString();
        objAddressBook.Name = objDatareader["Name"].ToString();
        objAddressBook.PhoneNumber =
        objDatareader["PhoneNumber"].ToString();
        // after the values are set add it to the list collection
        List.Add(objAddressBook);
    }
    // finally close the object
    objDatareader.Close();
}
```

# # LoadAddress(int intAddressid)

This is a overloaded method it will have the same logic as defined previously for “LoadAddress” method without parameters. Only that it will call

```
obaddressBookDB.GetAddresses(intAddressid);
```