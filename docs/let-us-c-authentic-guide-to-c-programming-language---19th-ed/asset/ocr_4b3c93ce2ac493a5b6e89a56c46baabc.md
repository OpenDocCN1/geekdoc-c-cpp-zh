int, float - no functions
string - fgets(), fputs()

+   • I/O is always done using a buffer of suitable size
+   High level file I/O functions manage the buffer themselves
+   While using Low level file I/O functions we have to manage the buffer

+   • Functions to open and close a file :
+   High level - fopen(), fclose()
+   Low level - open(), close()

+   • FILE *fp = fopen ( "temp.dat", "r" );
+   FILE is a structure declared in stdio.h
+   fopen() - Creates buffer, Creates structure
+   - Returns address of structure which is assigned to fp

+   • ch = fgetc ( fp ) ; - Reads char, Shifts pointer to next char
+   Returns ASCII value of character read
+   Returns EOF if no character is left for reading

+   • To read a file character by character till we do not reach the end :
+   while ( ( ch = fgetc ( fp ) ) != EOF )

+   • To read a file line by line till we do not reach the end :
+   char str[ 80 ] ;
+   while ( fgets ( fp, str, 79 ) != NULL )

+   • EOF and NULL are macros defined in stdio.h
+   #define EOF -1
+   #define NULL 0

+   • fopen() :
+   To open file for reading in text mode - "rt" or "r"
+   To open file for writing in text mode - "wt" or "w"
+   To open file for reading in binary mode - "rb"
+   To open file for writing in binary mode - "wb"

+   • Difference :
+   fs = fopen ( "s", "r" ) ; - Returns NULL if file is absent