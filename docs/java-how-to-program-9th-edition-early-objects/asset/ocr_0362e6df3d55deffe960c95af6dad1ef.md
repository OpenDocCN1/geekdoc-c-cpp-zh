```
```java
catch ( IOException ioException )
{
   ioException.printStackTrace();
} // end catch
} // end method closeConnection

// send message to client
private void sendData( String message )
{
   try // send object to client
   {
      output.writeObject( "SERVER>>> " + message );
      output.flush(); // flush output to client
      displayMessage( "\nSERVER>>> " + message );
   } // end try
   catch ( IOException ioException )
   {
      displayArea.append( "\nError writing object" );
   } // end catch
} // end method sendData

// manipulates displayArea in the event-dispatch thread
private void displayMessage( final String messageToDisplay )
{
   SwingUtilities.invokeLater(
      new Runnable()
      {
         public void run() // updates displayArea
         {
            displayArea.append( messageToDisplay ); // append message
         } // end method run
      } // end anonymous inner class
   ); // end call to SwingUtilities.invokeLater
} // end method displayMessage

// manipulates enterField in the event-dispatch thread
private void setTextFieldEditable( final boolean editable )
{
   SwingUtilities.invokeLater(
      new Runnable()
      {
         public void run() // sets enterField's editability
         {
            enterField.setEditable( editable );
         } // end method run
      } // end inner class
   ); // end call to SwingUtilities.invokeLater
} // end method setTextFieldEditable
} // end class Server
```
```

Fig. 27.5 | Server portion of a client/server stream-socket connection. (Part 4 of 4).