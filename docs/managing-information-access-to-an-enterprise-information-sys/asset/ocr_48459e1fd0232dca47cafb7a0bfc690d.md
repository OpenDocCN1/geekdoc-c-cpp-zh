```
buffer.setRequest_type("Buy_Sell");
buffer.setCompany_name(companyName);
buffer.setUserid(userID);
buffer.setNo_of_shares(dec(numberOfShares));
buffer.setUpdate_buy_sell("1");
buffer.fireElementEvents();
byte[] b = handler.getBytes();
return new GenericRecord(b);
}
```

+   - A J2C InteractionSpec (for example a CICS
+   com.ibm.connector2.cics.ECIInteractionSpec)

Example 2-2 shows a feature class creating a J2C CICS
ECIInteractionSpec.

# Example 2-2 Creating a J2C CICS InteractionSpec in a feature class

```
public InteractionSpec getInteractionSpec() {
ECIInteractionSpec is = new ECIInteractionSpec();
is.setCommareaLength(commAreaLength);
is.setInteractionVerb(ECIInteractionSpec.SYNC_SEND_RECEIVE);
is.setReplyLength(commAreaLength);
is.setTPName("TRDRR");
is.setFunctionName("TRADEBRL");
return is;
}
```

+   - JMS features that create a request data object and potentially handle a
+   response data object

The request or response data objects can be an XML document

+   ► Handle the response from a J2C connector or JDBC call to create a response
+   domain or general data object. (See “Domain objects” on page 28 for a
+   discussion on domain objects.)

For IMS and CICS ECI services, if you need to write code that works directly with
the byte buffers, you can use the WebSphere Studio Application Developer
Integration Editor to help you can generate helper classes and format handlers
from your IMS or CICS ECI application’s C structures or COBOL copybooks.