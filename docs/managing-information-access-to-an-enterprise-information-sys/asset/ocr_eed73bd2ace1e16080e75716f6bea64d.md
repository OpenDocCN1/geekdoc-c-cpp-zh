```
public void onMessage(javax.jms.Message msg) {
    StockOrderRequest request;
    StockOrderConfirmation confirmation = new StockOrderConfirmation();
    try {
        ObjectMessage m = (ObjectMessage) msg;
        request = (StockOrderRequest) m.getObject();
        confirmation.setStockOrderB0(request.getStockOrderB0());
        InitialContext ctx = new InitialContext();
        TraderIntegrationLocalHome localHome = (TraderIntegrationLocalHome)
        ctx.lookup("java:comp/env/ejb/TraderIntegration");
        TraderIntegrationLocal local = localHome.create();
        confirmation = local.invoke(request);
        confirmation.setMessage("Message was sent");
    } catch (CreateException e) {
        e.printStackTrace();
        confirmation.setMessage("Message could not be delivered");
    } catch (NamingException e) {
        e.printStackTrace();
        confirmation.setMessage("Message could not be delivered");
    } catch (JMSException e) {
        e.printStackTrace();
        confirmation.setMessage("Message not valid");
    }
}
```

The TraderIMSIntegration MDB receives and processes the incoming message but does not send a reply message. You can extend the bean by encapsulating the StockOrderConfirmation object into an ObjectMessage and by sending the message to a reply queue. The code snippet to add this feature is similar to the code shown in Example 6-6 on page 158. This example depicts client code that sends messages to the MDB.

To test the JMS channel of the Trader EIS component, we created a session bean and added the invokeNoResponse() method. To send a message, you first retrieve the connection factory and the queue to send to from JNDI. Then, you create a queue session and a sender object. Finally, you call the send() method at the sender object and pass the message that you have created.

The session EJB that provides the invokeNoResponse() method can now be easily integrated into BPEL processes. For this purpose, the service creation wizard of WebSphere Studio Application Developer Integration Edition is used (see Example 6-6 on page 158).