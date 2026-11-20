![](bbox=[0.273, 0.094, 0.792, 0.378])

Figure 8-18 QuoteOutput variable

+   3. Select **QuoteInput** in the variables box. In the Message tab, we use the JDBCConnector.wsdl file to map it to the STOCK INFO Request message type.

+   4. Select **Message**, and then click **Browse**. Navigate to the JDBC Adapter project and select the JDBCAdapter.wsdl file. Then select **STOCK INFO Request** from the drop-down list.

+   5. Select **QuoteOutput** in the variables box. In the Message tab, we use the JDBCConnector.wsdl file to map it to the STOCKINFOResponse message type.

+   6. Select **Message**, then click **Browse**. Navigate to the JDBCAdapter project and select the JDBCAdapter.wsdl file. Then select **STOCKINFOResponse** from the drop-down list. The result is shown in Figure 8-18.

+   7. Press Ctrl+S to save the BPEL process.

# Creating the data transformation snippet for InputVariable

You need to create a Java Snippet activity by clicking on the Java snippet icon and then clicking on the StockInfo Flow canvas, just between the Receive and Reply activities.

+   1. Enter **Assign StockInfo** as the Display Name. (The name will be automatically set without the spaces.) Use the transaction links to have the Receive flow to the Assign StockInfo then to the Reply.