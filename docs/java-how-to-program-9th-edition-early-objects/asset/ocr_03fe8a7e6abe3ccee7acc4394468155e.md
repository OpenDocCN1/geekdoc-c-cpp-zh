```
import javax.sql.rowset.JdbcRowSet;
import com.sun.rowset.JdbcRowSetImpl; // Sun's JdbcRowSet implementation

public class JdbcRowSetTest
{
   // JDBC driver name and database URL
   static final String DATABASE_URL = "jdbc:mysql://localhost/books";
   static final String USERNAME = "deitel";
   static final String PASSWORD = "deitel";

   // constructor connects to database, queries database, processes
   // results and displays results in window
   public JdbcRowSetTest()
   {
      // connect to database books and query database
      try
      {
         // specify properties of JdbcRowSet
         JdbcRowSet rowset = new JdbcRowSetImpl();
         rowset.setUrl( DATABASE_URL ); // set database URL
         rowset.setUsername( USERNAME ); // set username
         rowset.setPassword( PASSWORD ); // set password
         rowset.setCommand( "SELECT * FROM Authors" ); // set query
         rowset.execute(); // execute query

         // process query results
         ResultSetMetaData metaData = rowset.getMetaData();
         int numberOfColumns = metaData.getColumnCount();
         System.out.printf( "Authors Table of Books:%n%n" );

         // display rowset header
         for ( int i = 1; i <= numberOfColumns; i++ )
            System.out.printf( "%-8s\t", metaData.getColumnName( i ) );
         System.out.println();

         // display each row
         while ( rowset.next() )
         {
            for ( int i = 1; i <= numberOfColumns; i++ )
               System.out.printf( "%-8s\t", rowset.getObject( i ) );
            System.out.println();
         } // end while

         // close the underlying ResultSet, Statement and Connection
         rowset.close();
      } // end try
      catch ( SQLException sqlException )
      {
         sqlException.printStackTrace();
         System.exit( 1 );
      } // end catch
   } // end DisplayAuthors constructor
} // end class JdbcRowSetTest
```