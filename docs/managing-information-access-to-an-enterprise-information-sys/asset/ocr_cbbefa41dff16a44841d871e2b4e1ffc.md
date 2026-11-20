![](bbox=[0.163, 0.093, 0.775, 0.482])

Figure 9-12 Import XML schemas into WSDL interface definitions using the WSDL editor

+   4. From the Select wizard, navigate to the XSD file to import (for example, StockOrderConfirmation.xsd). Click OK.
+   5. Go to the Port Types section to define a new operation. Right-click the port type (for example, TraderSPInterface), and select **Add child → operation**. Enter the name of the operation (for example, invokeTraderSP).
+   6. To create input and output parameters, highlight the operation and select **Add child → Input** and **Add child → Output**.
+   7. Create a message that describes the input by highlighting the input and selecting **Set Message**. From the Specify Message wizard, choose the **Create a new Message** option, and enter the name of the message (for example, invokeTraderSPRequest). Also, specify the output message.
+   8. Messages comprise parts. Create a part for each message by highlighting the message and selecting **Add Child → Part**. Enter the name of the part (for example, request).
+   9. For the parts, set the type by right-clicking and selecting **Set Type**. From the Specify Type wizard, choose the **Select an existing type** option and select the type from the list (for example, xsd1:StockOrderRequest). (This is the data structure that you imported in step 4). Click **Finish**.