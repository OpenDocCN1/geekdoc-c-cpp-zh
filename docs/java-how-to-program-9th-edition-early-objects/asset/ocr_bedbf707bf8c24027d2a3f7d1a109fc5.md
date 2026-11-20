```
95   JOptionPane.showMessageDialog( this, message,
96     "Welcome", JOptionPane.INFORMATION_MESSAGE );
97   } // end method submitButtonActionPerformed
98
99   // main method begins execution
100  public static void main( String args[] )
101  {
102     java.awt.EventQueue.invokeLater(
103        new Runnable()
104        {
105           public void run()
106           {
107              new WelcomeSOAPClientJFrame().setVisible( true );
108           } // end method run
109        }; // end anonymous inner class
110     ); // end call to java.awt.EventQueue.invokeLater
111  } // end main
112
113  // Variables declaration - do not modify
114  private javax.swing.JLabel nameLabel;
115  private javax.swing.JTextField nameTextField;
116  private javax.swing.JButton submitButton;
117  } // End of variables declaration
118 } // end class WelcomeSOAPClientJFrame
```

![](bbox=[0.28, 0.49, 0.72, 0.62])

# Fig. 31.10 | Client desktop application for the WelcomeSOAP web service. (Part 2 of 2)

Lines 5–6 import the classes WelcomeSOAP and welcomeSOAPService that enable the client application to interact with the web service. Notice that we do not have import declarations for most of the GUI components used in this example. When you create a GUI in NetBeans, it uses fully qualified class names (such as javax.swing.JFrame in line 9), so import declarations are unnecessary.

Line 12 declares a variable of type WelcomeSOAP that will refer to the service endpoint interface object. Line 22 in the constructor creates an object of type WelcomeSOAPService. Line 23 uses this object’s getWelcomeSOAPPort method to obtain the WelcomeSOAP endpoint interface object that the application uses to invoke the web service’s methods.

The event handler for the Submit button (lines 88–97) first retrieves the name the user entered from nameTextField. It then calls the welcome method on the service endpoint interface object (line 94) to retrieve the welcome message from the web service. This object communicates with the web service on the client’s behalf. Once the message has been received, lines 95–96 display it in a message box by calling JOptionPane’s showMessageDialog method.