```
// return Class object that represents className
return Class.forName( className );
} // end try
catch ( Exception exception )
{
   exception.printStackTrace();
} // end catch
} // end method getConnection

return Object.class; // if problems occur above, assume type Object
} // end method getColumnClass

// get number of columns in ResultSet
public int getColumnCount() throws IllegalStateException
{
   // ensure database connection is available
   if ( !connectedToDatabase )
      throw new IllegalStateException( "Not Connected to Database" );

   // determine number of columns
   try
   {
      return metaData.getColumnCount();
   } // end try

   catch ( SQLException sqlException )
   {
      sqlException.printStackTrace();
   } // end catch

   return 0; // if problems occur above, return 0 for number of columns
} // end method getColumnCount

// get name of a particular column in ResultSet
public String getColumnName( int column ) throws IllegalStateException
{
   // ensure database connection is available
   if ( !connectedToDatabase )
      throw new IllegalStateException( "Not Connected to Database" );

   // determine column name
   try
   {
      return metaData.getColumnName( column + 1 );
   } // end try

   catch ( SQLException sqlException )
   {
      sqlException.printStackTrace();
   } // end catch

   return ""; // if problems, return empty string for column name
} // end method getColumnName
```

Fig. 28.25 | A TableModel that supplies ResultSet data to a JTable. (Part 3 of 5.)