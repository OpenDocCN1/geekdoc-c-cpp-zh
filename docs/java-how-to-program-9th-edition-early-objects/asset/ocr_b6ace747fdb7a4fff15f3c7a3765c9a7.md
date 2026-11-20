```
// obtains the difficulty level selected by the user
private void level1ComboBoxItemStateChanged(
   java.awt.event.ItemEvent evt
) {
   // indices start at 0, so add 1 to get the difficulty level
   difficulty = level1ComboBox.getSelectedIndex() + 1;
} // end method level1ComboBoxItemStateChanged

// main method begins execution
public static void main( String args[] )
{
   java.awt.EventQueue.invokeLater(
      new Runnable()
      {
         public void run()
         {
            new EquationGeneratorJSONClientJFrame().setVisible( true );
         } // end method run
      } // end anonymous inner class
   ); // end call to java.awt.EventQueue.invokeLater
} // end main

// Variables declaration - do not modify
private javax.swing.JLabel answerLabel;
private javax.swing.JTextField answerTextField;
private javax.swing.JButton checkAnswerButton;
private javax.swing.JLabel equationLabel;
private javax.swing.JButton generateButton;
private javax.swing.JComboBox level1ComboBox;
private javax.swing.JLabel level1Label;
private javax.swing.JComboBox operationComboBox;
private javax.swing.JLabel operationLabel;
private javax.swing.JLabel questionLabel;
// End of variables declaration
private EquationGeneratorJSONClientJFrame
```

Fig. 31.27 | Math-tutoring program using REST and JSON to generate equations. (Part 3 of 3.)

# 31.12 Wrap-Up

This chapter introduced web services—a set of technologies for building distributed systems in which system components communicate with one another over networks. In particular, we presented JAX-WS SOAP-based web services and JAX-RS REST-based web services. We learned that a web service is a class that allows client software to call the web service’s methods remotely via common data formats and protocols, such as XML, JSON, HTTP, SOAP and REST. We also benefits of distributed computing with web services. We explained how NetBeans and the JAX-WS and JAX-RS APIs facilitate publishing and consuming web services. We learned how to define web services and methods using both SOAP protocol and REST architecture, and how to return data in both XML and JSON formats. You consumed SOAP-based web services using proxy classes to call the web service’s methods. You also consumed REST-based web services by using class URL to