```
```
try // read records
{
// open file to read from beginning
input = new Scanner( new File( "clients.txt" ) );

while ( input.hasNext() ) // use the values from the file
{
record.setAccount( input.nextInt() ); // read account number
record.setFirstName( input.next() ); // read first name
record.setLastName( input.next() ); // read last name
record.setBalance( input.nextDouble() ); // read balance

// if proper account type, display record
if ( shouldDisplay( record.getAccount() ) )
{
System.out.printf( "%-10d%-12s%-12s%10.2f\n",
record.getAccount(), record.getFirstName(),
record.getLastName(), record.getBalance() );
} // end while
} // end try
catch ( NoSuchElementException elementException )
{
System.err.println( "File improperly formed." );
input.close();
System.exit( 1 );
} // end catch
catch ( IllegalStateException stateException )
{
System.err.println( "Error reading from file." );
System.exit( 1 );
} // end catch
catch ( FileNotFoundException fileNotFoundException )
{
System.err.println( "File cannot be found." );
System.exit( 1 );
} // end catch
finally
{
if ( input != null )
input.close(); // close the Scanner and the file
} // end finally
} // end method readRecords

// use record type to determine if record should be displayed
private boolean shouldDisplay( double balance )
{
if ( ( accountType == MenuOption.CREDIT_BALANCE )
&& ( balance < 0 ) )
return true;
else if ( ( accountType == MenuOption.DEBIT_BALANCE )
&& ( balance > 0 ) )
return true;
```
```

Fig. 17.12 | Credit-inquiry program. (Part 2 of 4).