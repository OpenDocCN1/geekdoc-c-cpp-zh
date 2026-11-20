```
puts ( "Unable to open master file\n" ) ;
exit ( 1 ) ;
}
tf = fopen ( "transact.dat", "r" ) ;
if ( tf == NULL )
{
puts ( "Unable to open transaction file\n" ) ;
fclose ( mf ) ;
exit ( 2 ) ;
}
uf = fopen ( "updated.dat", "w+" ) ;
if ( uf == NULL )
{
puts ( "Unable to create updated file\n" ) ;
fclose ( mf ) ;
fclose ( tf ) ;
exit ( 3 ) ;
}
while ( fread ( &add_del, sizeof ( struct transaction ), 1, tf ) == 1 )
{
fread ( &student, msz, 1, mf ) ;
/* if code = d, don't do anything */
if ( add_del.code == 'd' )
{
if ( student.rollno == add_del.rollup )
continue ;
else
{
/* code != d, write to updated file from master file */
while ( student.rollno != add_del.rollup )
{
fwrite ( &student, msz, 1, uf ) ;
fread ( &student, msz, 1, mf ) ;
}
}
continue ;
}
/* write all records from master file to updated file where
roll no of master file < roll no of transaction file */
{
( student.rollno < add_del.rollup )
{
```