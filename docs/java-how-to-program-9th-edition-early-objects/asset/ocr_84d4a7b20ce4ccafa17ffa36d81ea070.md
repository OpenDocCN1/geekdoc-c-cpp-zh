```
```java
else
   browseButtonActionPerformed( evt );
} // end method queryButtonActionPerformed

// handles call when a new value is entered in indexTextField
private void indexTextFieldActionPerformed( ActionEvent evt )
{
   currentEntryIndex =
      ( Integer.parseInt( indexTextField.getText() ) - 1 );

   if ( numberOfEntries != 0 && currentEntryIndex < numberOfEntries )
   {
      currentEntry = results.get( currentEntryIndex );
      idTextField.setText( "" + currentEntry.getAddressID() );
      firstNameTextField.setText( currentEntry.getFirstName() );
      lastNameTextField.setText( currentEntry.getLastName() );
      emailTextField.setText( currentEntry.getEmail() );
      phoneTextField.setText( currentEntry.getPhone() );
      maxTextField.setText( "" + numberOfEntries );
      indexTextField.setText( "" + ( currentEntryIndex + 1 ) );
   } // end if
} // end method indexTextFieldActionPerformed

// handles call when browseButton is clicked
private void browseButtonActionPerformed( ActionEvent evt )
{
   try
   {
      results = personQueries.getAllPeople();
      numberOfEntries = results.size();

      if ( numberOfEntries != 0 )
      {
         currentEntryIndex = 0;
         currentEntry = results.get( currentEntryIndex );
         idTextField.setText( "" + currentEntry.getAddressID() );
         firstNameTextField.setText( currentEntry.getFirstName() );
         lastNameTextField.setText( currentEntry.getLastName() );
         emailTextField.setText( currentEntry.getEmail() );
         phoneTextField.setText( currentEntry.getPhoneNumber() );
         maxTextField.setText( "" + numberOfEntries );
         indexTextField.setText( "" + ( currentEntryIndex + 1 ) );
         nextButton.setEnabled( true );
      } // end if

   } // end try
   catch ( Exception e )
   {
      e.printStackTrace();
   } // end catch
} // end method browseButtonActionPerformed
```
```