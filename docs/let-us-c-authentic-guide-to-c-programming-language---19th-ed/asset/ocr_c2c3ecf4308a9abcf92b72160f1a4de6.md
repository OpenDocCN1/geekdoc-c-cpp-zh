Any variable names other than argc, argv are ok

+   char *argv[] is an array of pointers to strings. So all arguments are received as strings and their addresses are stored in argv[]

+   Errors in reading / writing from / to a file can be detected using ferror() and reported using perror() :
+   ch = fgetc ( fp ) ;
+   if ( ferror() )
+   perror ( "Error while reading") ;

+   Most OSs predefine pointers for three standard files :
+   stdin - standard input device - keyboard
+   stdout - standard output device - monitor
+   stderr - standard error device - monitor

+   To use and give up these pointers, we need not use fopen() and fclose()

+   The statement ch = fgetc ( stdin ) would read a character from the keyboard

+   If a program uses stdin then using < at command prompt input can be redirected to be received from a file

+   If a program uses stdout and stderr then using > at command prompt output and error messages can be redirected to a file

+   The operators < and > are called redirection operators