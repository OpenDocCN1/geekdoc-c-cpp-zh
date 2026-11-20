4. Click **Implementation**, and on the implementation tab, enter the code shown in Example 8-5:

# Example 8-5 Data Transformation for Output Variable

```
STOCKINFOResponseMessage responseMessage = getQuoteOutput();
STOCKINFOElement infoElement = responseMessage.getReturnBodyPart();
//Printing results returned from adapter
System.out.println("Company: " + infoElement.getCOMPANY());
System.out.println("Stock Price: " + infoElement.getVALUE());
System.out.println("Symbol: " + infoElement.getSYMBOL());
System.out.println("Change: " + infoElement.getCHANGE());
int trend = infoElement.getTREND();
String move = "Flat";
if(trend == -1) move = "Down";
else if(trend == 1) move = "Up";
System.out.println("Trend: " + move);
//Set Results into Output Variable
```

5. Right-click in the code tab, then select **Source** → **Organize Imports** to resolve the types to set the values that are coming from the QuoteOutput to the OutputVariable variable. For now, you print the results.

6. Press Ctrl+S to save the BPEL process.

# Generating and deploying StockQuoteInfo service

Next, you generate the deploy code for the StockQuoteInfo service with an EJB binding to expose the service through a session bean:

+   1. Right-click the StockQuoteInfo.bpel file and choose **Enterprise Services** → **Generate BPEL Deploy Code**.

+   2. Select **ProcessPortType** and confirm that the EJB binding is selected as shown in Figure 8-22 on page 231. Click **OK** to generate the code.